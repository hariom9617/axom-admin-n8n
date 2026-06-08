# Axom N8N — Error Handling Strategy

## 3-Layer Error Defense

```
┌─────────────────────────────────────────────────────────────────┐
│  LAYER 1: Node-Level (Per Node)                                  │
│  ─────────────────────────────────────────────────────────────  │
│  • continueOnFail: true   → Non-critical nodes continue         │
│  • retryOnFail: true      → Critical nodes retry automatically  │
│  • maxTries: 3            → Max 3 attempts before giving up     │
│  • waitBetweenTries: 2000 → 2s initial backoff                  │
└─────────────────────────────────────────────────────────────────┘
            ↓ failure
┌─────────────────────────────────────────────────────────────────┐
│  LAYER 2: Workflow-Level (IF Nodes)                              │
│  ─────────────────────────────────────────────────────────────  │
│  • IF nodes check HTTP status codes                             │
│  • Code nodes validate response bodies                          │
│  • Switch nodes route to fallback paths                         │
│  • throw new Error() propagates to Layer 3                      │
└─────────────────────────────────────────────────────────────────┘
            ↓ unhandled
┌─────────────────────────────────────────────────────────────────┐
│  LAYER 3: Global Error Handler Workflow                          │
│  ─────────────────────────────────────────────────────────────  │
│  • Error Trigger catches ALL workflow errors                    │
│  • Formats error with context (workflow, execution, node)       │
│  • Simultaneously:                                              │
│    ├── Posts to Slack #n8n-errors channel                       │
│    ├── Sends email to admin@axom.agency                         │
│    └── Logs to Axom backend activity-logs                       │
└─────────────────────────────────────────────────────────────────┘
```

## Retry Strategy by Error Type

| HTTP Status | Meaning               | Retries | Backoff    | Action After Failure          |
|-------------|----------------------|---------|------------|-------------------------------|
| 401         | Unauthorized         | 1       | 0s         | Re-authenticate → retry once  |
| 429         | Rate Limited         | 3       | 60s linear | Alert team if persistent      |
| 500         | Server Error         | 3       | Exponential 2s→4s→8s | Alert + dead letter  |
| 503         | Service Unavailable  | 3       | 30s linear | Alert + postpone              |
| Timeout     | Network timeout      | 2       | 10s        | Alert if repeated             |
| OpenAI 429  | AI Rate Limited      | 3       | 30s linear | Use gpt-4o-mini fallback      |

## Node-Level Retry Configuration

```json
{
  "retryOnFail": true,
  "maxTries": 3,
  "waitBetweenTries": 2000,
  "continueOnFail": false
}
```

**Critical nodes** (continueOnFail: false — will abort workflow on failure):
- `Authenticate with Axom` — Must succeed for any workflow
- `Create Lead in Axom` — Core data creation
- `Create Project in Axom` — Core data creation
- `AI Lead Qualification` — Core business logic

**Non-critical nodes** (continueOnFail: true — workflow continues on failure):
- `Send Email` — Email failure shouldn't stop the process
- `Create CRM Contact` — Supplementary action
- `Send Slack Alert` — Monitoring only
- `Log CRM Interaction` — Audit only
- `Send In-App Notification` — Secondary channel

## Response Validation Pattern

Every HTTP node is followed by a Code node that validates:

```javascript
// Pattern used across all workflows
const resp = $input.first().json;
if (!resp.success || !resp.data) {
  throw new Error(`API call failed: ${JSON.stringify(resp)}`);
}
// Extract needed data
const entity = resp.data;
```

## Authentication Error Recovery

When a 401 is received mid-workflow:

```
401 Detected
    │
    ▼
Re-authenticate (POST /auth/login)
    │
    ├── Success → Retry original request with new token
    │
    └── Failure → Throw to Global Error Handler
```

Implementation: The `Authenticate with Axom` node is called at the start of every workflow and retries up to 3 times. Tokens are valid for 15 minutes. For long-running workflows, re-auth is triggered if needed.

## OpenAI Fallback Strategy

```javascript
// In AI nodes — if gpt-4o fails, system falls back to gpt-4o-mini
// and if both fail, use template-based fallback

try {
  // Primary: gpt-4o
  const result = await callOpenAI('gpt-4o', prompt);
} catch (primaryError) {
  try {
    // Fallback: gpt-4o-mini
    const result = await callOpenAI('gpt-4o-mini', prompt);
  } catch (fallbackError) {
    // Last resort: use hardcoded template
    return getDefaultTemplate(contentType);
  }
}
```

## Dead Letter Pattern

For failed proposal follow-ups and scheduled tasks, failed executions are logged to Axom:

```javascript
// Logged to activity-logs with action: 'workflow_error'
{
  action: 'workflow_error',
  resource: 'n8n_workflow',
  resourceName: workflowName,
  description: `N8N workflow error: ${errorMessage}`,
  metadata: { executionId, nodeError, errorMessage }
}
```

## Timeout Configuration

| Workflow Type | Execution Timeout |
|--------------|------------------|
| Webhook workflows | 300s (5 min) |
| Scheduled workflows | 600s (10 min) |
| AI Agent Router | 120s (2 min) |
| Shared Auth | 30s |

## Idempotency

Webhook workflows handle duplicate requests:
- Lead Capture: Axom backend deduplicates by email
- Proposal Generation: Workflow checks `proposalId` before creating
- Client Onboarding: Checks if project already exists for proposal
- All HTTP nodes use `continueOnFail` + response validation

## Monitoring Checklist

- [ ] Error Handler workflow is active
- [ ] Slack webhook URL is configured
- [ ] Admin email is receiving test alerts
- [ ] N8N execution history shows successful runs
- [ ] Backend activity logs show n8n entries
- [ ] All credentials are valid and not expired
