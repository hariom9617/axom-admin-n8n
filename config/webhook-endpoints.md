# Axom N8N — Webhook Endpoint Registry

## Base URL
```
Production:  https://n8n.axom.agency/webhook/
Development: http://localhost:5678/webhook/
```

## Webhook Endpoints

### 1. Lead Capture
```
POST /webhook/axom/lead-capture
Auth: X-Axom-Webhook-Secret header
Triggered by: Contact forms, CRM integrations, landing pages
```

**Request Body:**
```json
{
  "firstName": "string (required)",
  "lastName": "string",
  "email": "string",
  "phone": "string",
  "company": "string",
  "jobTitle": "string",
  "website": "string",
  "source": "website|referral|linkedin|cold_email|event|other (required)",
  "notes": "string",
  "budget": "string (e.g. '10000-25000')",
  "projectType": "Web Development|SEO|Content|Digital Marketing|Full Stack",
  "assignedTo": "userId (optional)",
  "tags": ["string"]
}
```

**Response:**
```json
{ "success": true, "message": "Lead received and queued for qualification" }
```

---

### 2. Proposal Generation
```
POST /webhook/axom/proposal-generate
Auth: X-Axom-Webhook-Secret header
Triggered by: Sales team, lead conversion
```

**Request Body:**
```json
{
  "leadId": "ObjectId (required if no clientId)",
  "clientId": "ObjectId (required if no leadId)",
  "projectType": "string (required)",
  "budget": "number",
  "timeline": "string (e.g. '4-6 weeks')",
  "requirements": "string",
  "services": ["UI/UX Design", "Frontend Dev", "Backend Dev", "SEO"],
  "templateType": "default|premium|minimal"
}
```

**Response:**
```json
{ "success": true, "message": "Proposal generation started" }
```

---

### 3. Client Onboarding
```
POST /webhook/axom/client-onboarding
Auth: X-Axom-Webhook-Secret header
Triggered by: Proposal accepted event from Axom backend
```

**Request Body:**
```json
{
  "proposalId": "ObjectId",
  "clientId": "ObjectId (required)",
  "assignedManagerId": "ObjectId"
}
```

**Response:**
```json
{ "success": true, "message": "Onboarding sequence initiated" }
```

---

### 4. AI Agent Router
```
POST /webhook/axom/ai-route
Auth: X-Axom-Webhook-Secret header
Triggered by: Frontend AI chat, API integrations
Response Mode: Synchronous (waits for AI response)
```

**Request Body:**
```json
{
  "prompt": "string (required)",
  "context": {
    "leadId": "string",
    "clientId": "string",
    "projectId": "string"
  },
  "requestType": "sales|proposal|seo|content|reporting|general",
  "entityId": "ObjectId",
  "entityType": "lead|client|project|task",
  "userId": "ObjectId",
  "organizationId": "ObjectId"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "output": "AI response string",
    "agentType": "sales|proposal|seo|content|reporting|general",
    "tokensUsed": 847,
    "executionSource": "db_agent|direct_openai",
    "requestId": "req_1234567890"
  }
}
```

---

### 5. Content Generation
```
POST /webhook/axom/content-gen
Auth: X-Axom-Webhook-Secret header
Triggered by: Content team requests, scheduled campaigns
```

**Request Body:**
```json
{
  "contentType": "blog_post|social_media|email_campaign|landing_page|case_study|press_release|newsletter (required)",
  "topic": "string (required)",
  "targetAudience": "string",
  "tone": "professional|casual|technical|inspirational",
  "keywords": ["keyword1", "keyword2"],
  "wordCount": 1000,
  "clientId": "ObjectId",
  "projectId": "ObjectId",
  "additionalInstructions": "string"
}
```

**Response:**
```json
{ "success": true, "message": "Content generation started" }
```

---

## Triggering Webhooks from Axom Backend

### Integration Pattern (add to Axom backend services)

```typescript
// axom-backend/src/services/n8n.service.ts
import axios from 'axios';

export class N8NService {
  private baseUrl = process.env.N8N_WEBHOOK_URL;
  private secret = process.env.AXOM_WEBHOOK_SECRET;

  private async trigger(path: string, data: object) {
    return axios.post(`${this.baseUrl}/${path}`, data, {
      headers: {
        'Content-Type': 'application/json',
        'X-Axom-Webhook-Secret': this.secret
      },
      timeout: 10000
    });
  }

  async onLeadCreated(lead: any) {
    return this.trigger('axom/lead-capture', {
      firstName: lead.firstName,
      lastName: lead.lastName,
      email: lead.email,
      phone: lead.phone,
      company: lead.company,
      source: lead.source,
      notes: lead.notes
    });
  }

  async onProposalAccepted(proposal: any, clientId: string, managerId: string) {
    return this.trigger('axom/client-onboarding', {
      proposalId: proposal._id,
      clientId,
      assignedManagerId: managerId
    });
  }

  async generateProposal(leadId: string, projectDetails: any) {
    return this.trigger('axom/proposal-generate', {
      leadId,
      ...projectDetails
    });
  }

  async routeAIRequest(prompt: string, context: any, userId: string) {
    const response = await this.trigger('axom/ai-route', {
      prompt,
      context,
      userId
    });
    return response.data;
  }
}
```

### Environment Variables for Axom Backend
```env
N8N_WEBHOOK_URL=https://n8n.axom.agency/webhook
AXOM_WEBHOOK_SECRET=whsec_your-webhook-secret-here
```

## Scheduled Workflows (No Webhook)

| Workflow | Schedule | Timezone |
|---------|----------|----------|
| Project Monitoring | Daily 8:00 AM Mon-Fri | Asia/Kolkata |
| Task Reminders | Daily 7:00 AM Mon-Fri | Asia/Kolkata |
| Proposal Follow-Up | Daily 9:00 AM Mon-Fri | Asia/Kolkata |
| Weekly Summary | Monday 6:00 AM | Asia/Kolkata |
| SEO Report | Monday 6:00 AM | Asia/Kolkata |
