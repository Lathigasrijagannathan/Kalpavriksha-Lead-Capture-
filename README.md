Kalpavriksha Interiors – Lead Capture Workflow

Project Overview

An automated lead-capture workflow designed for Kalpavriksha Interiors using n8n.

Workflow Components

1. Webhook Trigger – Receives incoming lead details through HTTP POST requests.
2. Edit Fields – Maps lead information and generates a unique Lead ID and received timestamp.
3. Lead Record – Prepares structured lead information for storage.

Lead Fields

- Lead ID
- Received At
- Name
- Email
- Phone
- Project Type
- Budget (INR)
- Area
- Assigned Designer
- Status

Testing

The workflow is tested using sample lead requests to verify webhook input and field mapping.

Project Files

- "docs/workflow-design.md"
- "docs/lead-sheet.csv"
- "workflows/lead-capture.json"
- "screenshots/"

Technology

- n8n
- Webhook
- JSON
- CSV
