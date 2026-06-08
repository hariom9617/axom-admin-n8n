# Axom N8N — Monitoring Strategy

## Monitoring Stack

```
┌─────────────────────────────────────────────────────────────────┐
│                    MONITORING LAYERS                             │
│                                                                  │
│  1. N8N UI           → Execution history, workflow status       │
│  2. Axom Backend     → Activity logs for all workflow runs      │
│  3. Slack Alerts     → Real-time error notifications            │
│  4. Email Alerts     → Admin digest for critical failures       │
│  5. Health Endpoint  → Uptime monitoring via external service   │
└─────────────────────────────────────────────────────────────────┘
```

## N8N Execution Dashboard

Access: `https://n8n.axom.agency/executions`

Key views:
- **All Executions** — Full history
- **Failed Executions** — Filter by error
- **Active** — Currently running workflows

## Health Check Endpoints

| Endpoint | Expected Response | Check Frequency |
|----------|------------------|-----------------|
| `GET /healthz` | `{ status: 'ok' }` | Every 5 min |
| `GET /metrics` | Prometheus metrics | Every 30s (Grafana) |

**Uptime Robot Setup:**
```
Monitor Type: HTTP(s)
URL: https://n8n.axom.agency/healthz
Interval: 5 minutes
Alert: Slack + Email on failure
```

## Workflow Health KPIs

Track these weekly:

| Metric | Target | Alert Threshold |
|--------|--------|-----------------|
| Lead Capture Success Rate | >99% | <95% |
| Proposal Generation Success | >98% | <90% |
| Follow-Up Email Delivery | >95% | <85% |
| Onboarding Task Creation | >99% | <95% |
| AI Response Time | <10s | >30s |
| Weekly Summary Generation | 100% | Any failure |
| Error Handler Trigger Count | <5/week | >20/week |

## Slack Alert Channels

| Channel | Triggers |
|---------|----------|
| `#n8n-errors` | All workflow failures |
| `#n8n-alerts` | Rate limit warnings, slow executions |
| `#n8n-leads` | New high-priority leads (score >70) |
| `#n8n-proposals` | Proposals generated, expiring soon |

## Axom Backend Activity Log Queries

Check N8N activity in Axom backend:
```
GET /api/v1/activity-logs?action=workflow_error&resource=n8n_workflow
GET /api/v1/activity-logs?action=workflow_success&resource=n8n_workflow
```

## Execution Data Retention

```env
EXECUTIONS_DATA_PRUNE=true
EXECUTIONS_DATA_MAX_AGE=720  # 30 days in hours
```

After 30 days, executions are pruned to save storage.
Error executions are always retained 90 days.

## Performance Monitoring

### Queue Depth (Redis)
```bash
redis-cli -h localhost -p 6379 llen bull:n8n-jobs:wait
redis-cli -h localhost -p 6379 llen bull:n8n-jobs:active
```

### Worker Status
```bash
docker logs axom-n8n-worker --tail 50
docker stats axom-n8n axom-n8n-worker
```

### Database Size (PostgreSQL)
```sql
SELECT schemaname, tablename, pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
FROM pg_tables WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;
```

## Alert Escalation Policy

```
Failure Detected
    │
    ├── 1st failure → Slack #n8n-errors
    │
    ├── 3 failures in 1 hour → Email to admin@axom.agency
    │
    └── Webhook down >5 min → PagerDuty/SMS to on-call
```

## Daily Monitoring Checklist

- [ ] Check N8N execution history (no unexpected failures)
- [ ] Verify cron triggers fired at correct times (8 AM, 7 AM, 9 AM)
- [ ] Check Slack #n8n-errors for any overnight issues
- [ ] Verify Redis queue is clear (no stuck jobs)
- [ ] Check Axom activity logs for workflow entries
- [ ] Review weekly summary report delivery (Mondays)

## Workflow Version Management

When updating workflows:
1. Export current workflow JSON (backup)
2. Deactivate workflow
3. Import updated JSON
4. Test with manual trigger
5. Reactivate workflow
6. Document version in CHANGELOG

## Disaster Recovery

**Scenario: N8N instance down**
1. Check Docker: `docker ps -a | grep n8n`
2. Restart: `docker compose restart n8n`
3. Check logs: `docker logs axom-n8n --tail 100`
4. If DB issue: Check PostgreSQL connectivity

**Scenario: Workflows all deactivated**
1. Check N8N credentials are still valid
2. Re-activate in order: Shared → Phase A → Phase B → Phase C
3. Test each with manual trigger

**Scenario: OpenAI quota exceeded**
1. Check OpenAI usage dashboard
2. Switch to `gpt-4o-mini` in affected workflows (lower cost)
3. Add billing alert in OpenAI at $100/month threshold
