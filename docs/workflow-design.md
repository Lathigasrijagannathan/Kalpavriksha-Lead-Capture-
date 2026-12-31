Kalpavriksha Interiors – Automated Lead Capture Workflow

1. Project Overview

Kalpavriksha Interiors needs an automated lead capture workflow to collect customer enquiries, validate lead information, store lead details, assign enquiries to the appropriate design team, and send confirmation notifications.

The proposed solution uses n8n to automate the lead management process and Google Sheets as the lead storage system.

The workflow is designed to reduce manual data entry, improve response time, and ensure that customer enquiries are recorded and handled systematically.

2. Project Objectives

- Automatically receive customer enquiries from a website form.
- Validate incoming lead information.
- Generate a unique Lead ID and received timestamp.
- Store valid leads in a centralized Google Sheet.
- Identify duplicate enquiries.
- Route leads based on project type and budget range.
- Assign leads to the appropriate design team.
- Send confirmation emails to customers.
- Notify the assigned design team.
- Handle workflow errors without silently losing lead information.

3. Workflow Architecture

The following Mermaid flowchart describes the proposed lead capture workflow.

```mermaid



flowchart TD
    A["Website Enquiry Form"] --> B["Webhook - Receive Lead"]
    B --> C["Edit Fields - Map Lead Data"]
    C --> D["Code - Generate Lead ID and Timestamp"]
    D --> E["IF - Validate Required Fields"]

    E -->|Invalid| F["Google Sheets - Log Invalid Lead"]
    F --> G["Gmail - Send Error Alert"]

    E -->|Valid| H["Google Sheets - Check Existing Lead"]
    H --> I{"IF - Duplicate Lead?"}

    I -->|Yes| J["Edit Fields - Mark Duplicate"]
    J --> K["Google Sheets - Update Lead Status"]

    I -->|No| L["Google Sheets - Append New Lead"]
    L --> M["Switch - Project Type"]

    M -->|Home| N["Switch - Home Budget Range"]
    M -->|Office| O["Switch - Office Budget Range"]

    N --> P["Edit Fields - Assign Home Designer"]
    O --> Q["Edit Fields - Assign Office Designer"]

    P --> R["Google Sheets - Update Assignment"]
    Q --> R

    R --> S["Gmail - Notify Assigned Designer"]
    S --> T["Gmail - Send Customer Confirmation"]
    T --> U["Google Sheets - Update Status"]
    U --> V["Lead Successfully Processed"]

    W["Error Trigger - Workflow Error"] --> X["Google Sheets - Log Error"]
    X --> Y["Gmail - Notify Administrator"]
    Y --> Z["Manual Recovery Required"]
    Y --> Z["Manual Recovery Required"]
```

## 4. Workflow Steps and Planned n8n Node Types

Step 1: Receive Customer Enquiry

Node Type: Webhook

The workflow starts when a customer submits an enquiry through the website form.

The Webhook node receives the incoming customer information using an HTTP POST request.

Expected input fields:

- Name
- Email
- Phone
- Project Type
- Budget
- Area

Step 2: Map Incoming Lead Data

Node Type: Edit Fields

The Edit Fields node maps the incoming form information into a consistent structure.

It prepares the required fields for further processing and ensures that the data follows the lead sheet format.

Step 3: Generate Lead ID and Timestamp

Node Type: Code

The Code node generates a unique Lead ID for each enquiry and records the date and time when the lead is received.

Example:

- Lead ID: KVI-10001
- Received At: Automatically generated timestamp

Step 4: Validate Lead Information

Node Type: IF

The IF node checks whether the required customer information is available.

Validation includes:

- Customer name is present.
- Email address is present.
- Phone number is present.
- Project type is provided.
- Budget information is available.

If the required information is missing, the lead is treated as invalid and sent to the error logging path.

If the information is valid, the workflow continues.

Step 5: Check Duplicate Leads

Node Type: Google Sheets - Lookup Row, followed by IF

The workflow checks the existing lead sheet to identify whether the same enquiry has already been recorded.

The duplicate check can use the customer's email address and other available lead details.

If a matching lead is found, the workflow marks the enquiry as a duplicate.

If no matching lead is found, the workflow continues with a new lead record.

Step 6: Store the New Lead

Node Type: Google Sheets - Append Row

Valid, non-duplicate leads are added as new rows in the Google Sheet.

This ensures that each accepted enquiry is recorded before further assignment and notification steps.

Step 7: Route Leads by Project Type

Node Type: Switch

The Switch node checks the project type and routes the lead into the appropriate category.

The two main categories are:

- Home Interior Projects
- Office Interior Projects

Step 8: Categorize Leads by Budget

Node Type: Switch

The Switch node categorizes the lead based on the customer's budget.

The proposed budget categories are:

- Basic
- Standard
- Premium

The actual budget boundaries will be configured according to Kalpavriksha Interiors' business requirements.

This helps the team prioritize and handle enquiries appropriately.

Step 9: Assign the Appropriate Designer

Node Type: Edit Fields

The Edit Fields node assigns the lead to the appropriate design team based on the project type and budget category.

The assigned designer information is added to the lead record.

Step 10: Update the Lead Sheet

Node Type: Google Sheets - Update Row

The lead sheet is updated with the assigned designer and current processing status.

This keeps the lead information organized and accessible to the team.

Step 11: Notify the Assigned Designer

Node Type: Gmail - Send Message

An email notification is sent to the assigned designer with the relevant customer enquiry details.

This helps the design team follow up with the customer.

Step 12: Send Customer Confirmation

Node Type: Gmail - Send Message

The customer receives an automated confirmation email acknowledging that the enquiry has been received.

Step 13: Update Lead Status

Node Type: Google Sheets - Update Row

After the notification steps are completed, the lead status is updated to indicate that the enquiry has been processed.

5. Lead Sheet Structure

The Google Sheet will store the following columns:

Column Name| Description
lead_id| Unique identifier for each lead
received_at| Date and time when the enquiry was received
name| Customer name
email| Customer email address
phone| Customer phone number
project_type| Home or Office
budget_inr| Customer budget in INR
area| Customer location or project area
assigned_designer| Assigned designer or design team
status| Current lead processing status

Sample Lead Records

The following five records demonstrate the proposed lead sheet structure.

lead_id| received_at| name| email| phone| project_type| budget_inr| area| assigned_designer| status
KVI-10001| 2026-12-31T09:00:00| Arun Kumar| arun@example.com| 9876543210| Home| 1500000| Chennai| Home Design Team| New
KVI-10002| 2026-12-31T09:10:00| Divya Raj| divya@example.com| 9876543211| Office| 2500000| Ambattur| Office Design Team| New
KVI-10003| 2026-12-31T09:20:00| Karthik S| karthik@example.com| 9876543212| Home| 900000| Avadi| Home Design Team| New
KVI-10004| 2026-12-31T09:30:00| Meena R| meena@example.com| 9876543213| Office| 1800000| Porur| Office Design Team| New
KVI-10005| 2026-12-31T09:40:00| Priya N| priya@example.com| 9876543214| Home| 3200000| Anna Nagar| Home Design Team| New

6. Lead Routing Strategy

The workflow uses two main routing conditions.

Project Type Routing

- Home enquiries are routed to the Home Design Team.
- Office enquiries are routed to the Office Design Team.

Budget-Based Routing

The workflow categorizes the budget into three proposed levels:

- Basic
- Standard
- Premium

The budget thresholds and designer assignment rules will be finalized with the business team before implementation.

7. Error Handling and Recovery

The workflow includes error-handling mechanisms to reduce the risk of losing customer enquiries.

Invalid Lead Information

Planned Node Types: IF, Google Sheets - Append Row, Gmail - Send Message

If required customer information is missing, the workflow records the invalid enquiry and sends an alert for review.

Duplicate Enquiries

Planned Node Types: Google Sheets - Lookup Row, IF, Google Sheets - Update Row

Duplicate enquiries are identified and marked so that the team can review them without creating an unnecessary new lead record.

Workflow Execution Errors

Planned Node Types: Error Trigger, Google Sheets - Append Row, Gmail - Send Message

A separate error-handling workflow uses the Error Trigger node to capture execution failures.

The error details are recorded, and an administrator is notified so that the issue can be investigated and manually recovered.

Manual Recovery

If an automated step fails, the team can review the recorded lead and error details and complete the necessary follow-up manually.

8. Proposed Technology Stack

Technology| Purpose
n8n| Workflow automation
Webhook| Receive website enquiries
Google Sheets| Store and manage lead records
Gmail| Send customer and designer notifications
Code Node| Generate Lead ID and timestamp
IF Node| Validate and check conditions
Switch Node| Route leads by project type and budget

9. Expected Outcome

The proposed workflow will provide a structured and automated lead management process for Kalpavriksha Interiors.

It will help the business:

- Capture customer enquiries automatically.
- Maintain organized lead records.
- Reduce manual data entry.
- Identify duplicate and invalid enquiries.
- Route leads to the appropriate design team.
- Improve customer communication.
- Track lead processing status.
- Identify and recover workflow errors.

Project Status: Workflow design and architecture proposal. Actual implementation and testing are handled separately.
