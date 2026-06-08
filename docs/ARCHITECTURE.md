# Axom Nexus — N8N Automation Architecture

## Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         AXOM NEXUS PLATFORM                             │
│                                                                         │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────────────┐  │
│  │   Frontend   │    │   Backend    │    │      N8N Layer           │  │
│  │  (Next.js)   │◄──►│  (Express)   │◄──►│  (Automation Engine)    │  │
│  └──────────────┘    └──────┬───────┘    └──────────┬───────────────┘  │
│                             │                       │                   │
│                    ┌────────┴────────┐    ┌─────────┴──────────┐       │
│                    │   MongoDB       │    │   Webhooks         │       │
│                    │   Redis         │    │   Schedulers       │       │
│                    │   S3/Cloudinary │    │   AI Chains        │       │
│                    └─────────────────┘    └────────────────────┘       │
└─────────────────────────────────────────────────────────────────────────┘
```

## N8N Deployment Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    N8N INSTANCE                          │
│                                                         │
│  Port: 5678  |  Base URL: http://localhost:5678         │
│  Webhook URL: https://n8n.axom.agency                   │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │              WORKFLOW REGISTRY                   │   │
│  │                                                  │   │
│  │  PHASE A — HIGHEST PRIORITY                      │   │
│  │  ├── 01 Lead Capture & Qualification             │   │
│  │  ├── 02 Proposal Generation                      │   │
│  │  ├── 03 Proposal Follow-Up                       │   │
│  │  └── 04 Client Onboarding                        │   │
│  │                                                  │   │
│  │  PHASE B — OPERATIONAL                           │   │
│  │  ├── 05 Project Monitoring                       │   │
│  │  ├── 06 Task Reminder                            │   │
│  │  └── 07 Weekly Project Summary                   │   │
│  │                                                  │   │
│  │  PHASE C — GROWTH                                │   │
│  │  ├── 08 AI Agent Router                          │   │
│  │  ├── 09 Content Automation                       │   │
│  │  └── 10 SEO Reporting                            │   │
│  │                                                  │   │
│  │  SHARED                                          │   │
│  │  ├── Error Handler                               │   │
│  │  └── Auth Token Refresh                          │   │
│  └─────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

## Data Flow

```
External Trigger (Webhook/Schedule/Manual)
        │
        ▼
┌───────────────┐
│  Auth Node    │  POST /api/v1/auth/login → accessToken
└───────┬───────┘
        │
        ▼
┌───────────────┐
│  Data Fetch   │  GET /api/v1/* → entity data
└───────┬───────┘
        │
        ▼
┌───────────────┐
│  OpenAI Node  │  Process / Generate / Classify
└───────┬───────┘
        │
        ▼
┌───────────────┐
│  API Update   │  POST/PATCH /api/v1/* → persist result
└───────┬───────┘
        │
        ▼
┌───────────────┐
│  Notify Node  │  Email / In-App Notification
└───────┬───────┘
        │
        ▼
┌───────────────┐
│  Error Check  │  IF error → Error Handler workflow
└───────────────┘
```

## Credential Architecture

| Credential Name        | Type          | Used In                              |
|------------------------|---------------|--------------------------------------|
| `axom-api-credentials` | HTTP Header   | All workflows (Bearer token)         |
| `openai-credentials`   | OpenAI API    | All AI workflows                     |
| `smtp-credentials`     | SMTP          | Email notifications                  |
| `axom-webhook-secret`  | Header Auth   | Incoming webhook validation          |

## Webhook Design

| Workflow              | Path                                    | Method | Auth        |
|-----------------------|-----------------------------------------|--------|-------------|
| Lead Capture          | `/webhook/axom/lead-capture`            | POST   | Header Auth |
| Proposal Generate     | `/webhook/axom/proposal-generate`       | POST   | Header Auth |
| Proposal Follow-Up    | Schedule (daily 9 AM)                   | CRON   | —           |
| Client Onboarding     | `/webhook/axom/client-onboarding`       | POST   | Header Auth |
| Project Monitoring    | Schedule (daily 8 AM)                   | CRON   | —           |
| Task Reminder         | Schedule (daily 7 AM)                   | CRON   | —           |
| Weekly Summary        | Schedule (Monday 6 AM)                  | CRON   | —           |
| AI Agent Router       | `/webhook/axom/ai-route`                | POST   | Header Auth |
| Content Automation    | `/webhook/axom/content-gen`             | POST   | Header Auth |
| SEO Reporting         | Schedule (Monday 6 AM)                  | CRON   | —           |

## Error Handling Strategy

### 3-Layer Error Defense

```
Layer 1: Node-Level   → tryMe flag on each HTTP node, retry 3×
Layer 2: Workflow     → IF node checks HTTP status codes
Layer 3: Global       → Error Trigger → Slack/Email alert + log to backend
```

### Retry Logic

| Scenario              | Max Retries | Backoff         | On Final Failure        |
|-----------------------|-------------|-----------------|-------------------------|
| Backend API 5xx       | 3           | Exponential 2s  | Alert + Dead Letter     |
| Backend API 401       | 1           | —               | Re-auth → Retry once    |
| Backend API 429       | 3           | Linear 60s      | Alert + Queue           |
| OpenAI API Error      | 2           | Linear 30s      | Fallback prompt         |
| Webhook Timeout       | 0           | —               | Respond 200 immediately |

## Monitoring Strategy

1. **N8N Built-in**: Execution history visible in N8N UI
2. **Backend Activity Logs**: Each workflow posts to `/api/v1/activity-logs`
3. **Error Workflow**: Global error catcher sends to Slack + stores in DB
4. **Health Checks**: Uptime Robot pings N8N `/healthz` every 5 min

## Security

- All webhook endpoints protected with `X-Axom-Webhook-Secret` header
- API credentials stored as N8N encrypted credentials (never in workflow JSON)
- Webhook URLs not guessable (random UUID suffix)
- N8N instance behind reverse proxy (Nginx) with TLS
- Rate limit awareness: N8N respects 429 responses with backoff
