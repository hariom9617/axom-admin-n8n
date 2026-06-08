# Axom N8N Credential Setup Guide

## Required Credentials (create all before activating workflows)

---

## 1. `Axom API Bearer` — HTTP Header Auth

Used by all workflows to call Axom backend APIs.

**N8N Setup:**
1. Go to **Credentials** → **New** → Search: `Header Auth`
2. Configure:
   - **Name:** `Axom API Bearer`
   - **Name (header):** `Authorization`
   - **Value:** `Bearer <runtime-token>` ← This is dynamic; the workflows refresh this themselves
3. Save

> **Note:** Workflows authenticate via login endpoint and inject the token dynamically.
> This credential is for webhook validation only.

---

## 2. `Axom Webhook Secret` — HTTP Header Auth

Used to validate incoming webhooks from external sources.

**N8N Setup:**
1. Go to **Credentials** → **New** → Search: `Header Auth`
2. Configure:
   - **Name:** `Axom Webhook Secret`
   - **Name (header):** `X-Axom-Webhook-Secret`
   - **Value:** `<your-AXOM_WEBHOOK_SECRET from .env>`
3. Save

**Sending webhook requests:**
```bash
curl -X POST https://n8n.axom.agency/webhook/axom/lead-capture \
  -H "Content-Type: application/json" \
  -H "X-Axom-Webhook-Secret: whsec_your-webhook-secret-here" \
  -d '{
    "firstName": "John",
    "lastName": "Doe",
    "email": "john@startup.io",
    "company": "StartupIO",
    "source": "website",
    "budget": "15000",
    "projectType": "Web Development"
  }'
```

---

## 3. `Axom OpenAI` — OpenAI API

Used by all AI generation nodes.

**N8N Setup:**
1. Go to **Credentials** → **New** → Search: `OpenAI`
2. Configure:
   - **Name:** `Axom OpenAI`
   - **API Key:** `sk-proj-your-openai-api-key-here`
   - **Organization ID:** `org-your-org-id` (optional)
3. Save

**Required OpenAI Models:**
- `gpt-4o` — Primary model (proposal gen, onboarding, analysis)
- `gpt-4o-mini` — Fast model (routing, classification, simple tasks)

---

## 4. `Axom SMTP` — SMTP Email

Used by all email notification nodes.

**N8N Setup:**
1. Go to **Credentials** → **New** → Search: `SMTP`
2. Configure:
   - **Name:** `Axom SMTP`
   - **Host:** `smtp.gmail.com`
   - **Port:** `587`
   - **User:** `noreply@axom.agency`
   - **Password:** `your-app-password`
   - **SSL:** `STARTTLS`
3. Save

**Gmail App Password Setup:**
1. Go to Google Account → Security → 2-Step Verification (enable if not done)
2. Go to App Passwords → Select: Mail + Other Device → Name: "Axom N8N"
3. Copy the 16-character app password
4. Use this in the SMTP credential (not your Google password)

---

## 5. Environment Variables in N8N

Set these in N8N's environment (via docker-compose.yml or .env):

```env
AXOM_API_BASE_URL=http://axom-backend:5000/api/v1
AXOM_SERVICE_EMAIL=n8n-service@axom.agency
AXOM_SERVICE_PASSWORD=N8nService@Axom2026!
AXOM_WEBHOOK_SECRET=whsec_your-webhook-secret-here
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/...
SMTP_FROM_EMAIL=noreply@axom.agency
N8N_EDITOR_BASE_URL=https://n8n.axom.agency
```

Access in workflow nodes via: `{{ $env.AXOM_API_BASE_URL }}`

---

## 6. Axom Service Account

Create a dedicated service account in Axom for N8N:

```bash
# Via Axom API
POST /api/v1/auth/register
{
  "firstName": "N8N",
  "lastName": "Service",
  "email": "n8n-service@axom.agency",
  "password": "N8nService@Axom2026!",
  "role": "admin"
}
```

**Required permissions for service account:**
- leads: RCUD
- clients: RCUD
- projects: RCUD
- tasks: RCUD
- proposals: RCUD
- crm: RCUD
- notifications: RCU
- ai-agents: RCUD
- reports: RCU
- activity-logs: RC

---

## 7. Credential ID Mapping

After creating credentials, update these IDs in workflow JSON files:

| Credential in JSON | N8N Credential Name |
|-------------------|---------------------|
| `axom-webhook-secret` | `Axom Webhook Secret` |
| `openai-credentials` | `Axom OpenAI` |
| `smtp-credentials` | `Axom SMTP` |
| `axom-api-credentials` | `Axom API Bearer` |

> In N8N, go to each workflow → each credential node → select the correct credential from dropdown.

---

## 8. Workflow Activation Order

Activate workflows in this order to ensure dependencies are satisfied:

1. `SHARED — Global Error Handler` ← activate first
2. `SHARED — Auth Token Refresh`
3. `PHASE A-1 — Lead Capture & AI Qualification`
4. `PHASE A-2 — AI Proposal Generation`
5. `PHASE A-3 — Proposal Follow-Up Automation`
6. `PHASE A-4 — Client Onboarding Automation`
7. `PHASE B-5 — Project Health Monitoring`
8. `PHASE B-6 — Task Due Date Reminders`
9. `PHASE B-7 — Weekly Project Summary Report`
10. `PHASE C-8 — AI Agent Router`
11. `PHASE C-9 — Content Automation Pipeline`
12. `PHASE C-10 — SEO Reporting & Analysis`
