🧩 CRM Automation System

A smart AI-powered Customer Relationship Management (CRM) automation built using n8n, OpenAI, and Google Workspace.
It automatically tracks leads, sends follow-up emails, manages reports, and updates customer data — saving time and ensuring no opportunity is missed.

🧠 Overview

The CRM Automation System is designed to automate repetitive CRM workflows such as:

Capturing new leads from forms or APIs

Generating personalized follow-up messages using AI

Updating customer details in Google Sheets / Airtable

Sending reminders or notifications to the sales team

Generating weekly performance reports for managers

This automation ensures your CRM operates efficiently, with zero manual effort and full transparency.

🧰 Tech Stack
Category	Tools / Services
Automation Engine	n8n (Self-Hosted)

AI Text Generation	OpenAI GPT-4o-mini

Database / Storage	Google Sheets / Airtable
Email Communication	Gmail API
Notifications (Optional)	Slack / Twilio
Reporting	Google Docs + Sheets
🧱 System Architecture
┌──────────────┐    ┌──────────────┐     ┌────────────┐
│ Lead Source  │──▶ │  n8n Flow    │ ───▶│  OpenAI    │
│ (Forms/API)  │    │ (Orchestrator)│     │ Text Engine│
└──────────────┘    └──────┬───────┘     └──────┬─────┘
                            │                   │
                            ▼                   ▼
                     ┌────────────┐     ┌──────────────┐
                     │ Google     │     │ Gmail / Slack│
                     │ Sheets CRM │     │ Notification │
                     └────┬───────┘     └──────┬───────┘
                          │                   │
                          ▼                   ▼
                     ┌────────────┐     ┌──────────────┐
                     │ Reports    │◀───▶│ Google Docs  │
                     │ Generator  │     │ / Drive      │
                     └────────────┘     └──────────────┘

⚙️ Setup Guide
1️⃣ Prerequisites

n8n installed (Self-hosted or Cloud)

Google Cloud Service Account for Sheets, Docs, Gmail

OpenAI API key

(Optional) Slack / Twilio API for alerts

2️⃣ Environment Variables

Create a .env file in your root directory:

TIMEZONE=Asia/Kolkata
N8N_WEBHOOK_URL=https://your-n8n-instance/webhook

OPENAI_API_KEY=sk-xxxx
OPENAI_MODEL=gpt-4o-mini

GOOGLE_APPLICATION_CREDENTIALS=/workspace/keys/google-sa.json
CRM_SHEET_ID=your_google_sheet_id
MANAGER_EMAIL=manager@example.com

# Optional Integrations
SLACK_WEBHOOK_URL=https://hooks.slack.com/...
TWILIO_ACCOUNT_SID=xxxx
TWILIO_AUTH_TOKEN=xxxx
TWILIO_PHONE_NUMBER=+91xxxx

🧩 Workflows
A. Lead_Capture_Workflow

Purpose: Captures and stores new leads automatically.
Flow:

Trigger via Webhook (from form or website)

Validate data (name, email, company)

Save lead data to Google Sheet

Generate personalized thank-you email using OpenAI

Send welcome email through Gmail Node

B. Follow_Up_Automation

Purpose: Sends smart follow-ups for inactive leads.
Flow:

Scheduled daily trigger (Cron node)

Fetch leads not contacted in last 7 days

Generate context-based follow-up message with OpenAI

Send email via Gmail

Update Sheet column Last Contacted

C. CRM_Reporting_Workflow

Purpose: Weekly summary of leads, status, and conversions.
Flow:

Trigger: Every Friday 17:00 IST

Pull data from CRM Sheet

Create report in Google Docs (using a report template)

Email report to manager (Gmail node)

Archive report to Drive /Reports/YYYY/MM/Week-XX

D. Alerts_And_Escalation

Purpose: Notify sales team of high-priority leads.
Flow:

Detect leads with tag “Hot Lead”

Send Slack message or Twilio SMS

Assign lead to next available sales executive

🧾 Google Sheet Structure
Lead ID	Name	Email	Phone	Status	Last Contacted	Notes
001	John Doe	john@abc.com
	9876543210	New Lead	2025-11-06	Interested in demo
🧠 Example Prompt (Follow-up Message)
You are an expert sales assistant for {{brand_name}}.
Write a polite follow-up email to {{lead_name}} reminding them about their inquiry.
Keep it concise, professional, and friendly.
Add one relevant emoji and a closing CTA.
Output: plain text only.

📊 Weekly Report Example

Title: CRM Weekly Summary – Week 45
Period: Oct 30 – Nov 6, 2025

Metric	Value
Total Leads	152
Converted Leads	48
Pending Follow-ups	26
Avg. Response Time	1.2 days

Top 3 Sales Performers:

Meena R. (15 conversions)

Gowtham V. (12 conversions)

Rajesh P. (11 conversions)

🧩 Troubleshooting
Issue	Cause	Fix
“No data in Google Sheet”	Wrong Sheet ID	Update workflow constant
“Gmail node error 403”	Unauthorized SA	Share Gmail access with Service Account
“Empty email body”	AI prompt error	Add Output guard “plain text only”
Slack alert not sent	Invalid webhook URL	Recreate webhook in Slack App
🚀 Recommended Scheduling
Workflow	Schedule	Purpose
Lead Capture	On Demand (Webhook)	Capture live form submissions
Follow-up Automation	Daily 10:00 AM	Maintain customer engagement
Weekly Report	Friday 17:00 IST	Manager performance tracking
Alerts	Real-time	High-priority notifications
🧱 Folder Structure
crm-automation/
├─ /n8n-exports/               # n8n workflow JSON exports
├─ /prompts/                   # AI prompt templates
│  ├─ follow_up.md
│  └─ thank_you.md
├─ /templates/                 # Report templates
│  └─ weekly_report.md
├─ .env.example
├─ LICENSE
└─ README.md

🧩 Extensions

✅ Integrate with HubSpot CRM API
✅ Add WhatsApp automation via Twilio
✅ Connect Power BI / Google Data Studio for advanced visualization
✅ Implement AI-based lead scoring model

💼 Why This Project Matters

Automates 80% of CRM repetitive tasks

Ensures timely customer follow-ups

Centralizes sales data and reporting

Demonstrates AI + Automation integration
