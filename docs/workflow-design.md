Kalpavriksha Interiors

Automated Lead Capture – Workflow Design

Project: Lead Capture and Designer Assignment Automation
Business: Kalpavriksha Interiors
Location: Chennai, Tamil Nadu, India
Platform: n8n Workflow Automation
Document Type: Technical Workflow Design

---

1. Project Overview

Kalpavriksha Interiors receives home and office interior design enquiries through its website. Currently, enquiries are manually transferred into spreadsheets, which can cause delayed responses and missed leads.

This workflow automates the complete lead capture process, from receiving a website enquiry to storing customer information, assigning the appropriate designer, and sending confirmation emails.

Project Objectives

- Capture every website enquiry automatically.
- Validate and standardize customer information.
- Prevent duplicate lead records.
- Store lead information in Google Sheets.
- Route home and office projects to the appropriate designer.
- Use budget bands to determine project priority.
- Notify assigned designers automatically.
- Send confirmation emails to customers.
- Handle failures through retries, error logging, and alerts.

---

2. Workflow Architecture

The following diagram illustrates the complete lead capture process.

flowchart TD
    A([Website Form Submission]) --> B[Webhook Node]
    B --> C[Edit Fields Node - Normalize Data]
    C --> D[Code Node - Generate Lead ID and Timestamp]
    D --> E[IF Node - Validate Required Fields]

    E -->|Invalid| F[Error Log - Google Sheets]
    F --> G[Email Alert - Studio Head]

    E -->|Valid| H[Google Sheets - Check Duplicate]
    H --> I{IF Node - Duplicate Lead?}

    I -->|Yes| J[Update Existing Lead / Log Duplicate]
    I -->|No| K[Google Sheets - Append Lead]

    K --> L[Switch Node - Project Type]

    L -->|Home| M[Home Designer Routing]
    L -->|Office| N[Office Designer Routing]

    M --> O[Switch Node - Budget Band]
    N --> O

    O -->|Below 5 Lakhs| P[Basic Priority]
    O -->|5 to 15 Lakhs| Q[Standard Priority]
    O -->|Above 15 Lakhs| R[Premium Priority]

    P --> S[Edit Fields - Assign Designer]
    Q --> S
    R --> S

    S --> T[Google Sheets - Update Lead]
    T --> U[Send Email - Designer Notification]
    U --> V[Send Email - Customer Confirmation]
    V --> W[Google Sheets - Update Lead Status]
    W --> X([Lead Successfully Processed])

    B -.-> Y[Error Trigger Workflow]
    H -.-> Y
    K -.-> Y
    T -.-> Y
    U -.-> Y
    V -.-> Y
    Y --> Z[Error Logging and Retry]
    Z --> AA[Email Alert - Studio Head]

---

3. Detailed Workflow Steps and n8n Node Types

Step 1: Receive Website Enquiry

Node: Webhook

- Trigger the workflow whenever a customer submits the website enquiry form.
- Receive customer name, email, phone number, project type, budget, and area.
- Accept incoming POST requests.
- Capture the original request for troubleshooting.

Step 2: Normalize Customer Data

Node: Edit Fields (Set)

- Standardize field names and formats.
- Remove unnecessary whitespace.
- Normalize email formatting.
- Prepare consistent data for validation.

Step 3: Generate Lead Identification

Node: Code

- Generate a unique lead ID.
- Record the enquiry timestamp.
- Prepare a consistent lead record.
- Use the lead ID to support duplicate detection and tracking.

Step 4: Validate Enquiry

Node: IF

Check:

- Customer name is present.
- Email address is valid.
- Phone number is valid.
- Project type is Home or Office.
- Budget is a valid positive amount.

Invalid enquiries are recorded in an error log and reported to the studio head.

Step 5: Duplicate Detection

Nodes: Google Sheets and IF

- Search existing records using a stable enquiry identifier.
- Check whether the lead has already been processed.
- Avoid creating duplicate records.
- Update or flag an existing record when appropriate.

Step 6: Store Lead Information

Node: Google Sheets – Append Row

- Save each new valid lead immediately.
- Generate a permanent lead record.
- Set the initial status to New.
- Preserve the lead before performing notification tasks.

Step 7: Route by Project Type

Node: Switch

Two routing paths:

Home Projects

- Route to the home interior design team.
- Select an available home designer.

Office Projects

- Route to the office interior design team.
- Select an available office designer.

Step 8: Budget-Based Prioritization

Node: Switch

Classify the project budget into three bands:

Budget range| Category
Below ₹5,00,000| Basic
₹5,00,000–₹15,00,000| Standard
Above ₹15,00,000| Premium

Use the project category and budget band together when selecting the appropriate designer.

Designer names and availability should be maintained in configurable assignment rules rather than hardcoded assumptions.

Step 9: Assign Designer

Node: Edit Fields (Set)

- Store the assigned designer.
- Preserve the project type and budget category.
- Prepare the notification details.
- Update the lead assignment.

Step 10: Update Lead Sheet

Node: Google Sheets – Update Row

- Update the assigned designer.
- Change the lead status to Assigned.
- Preserve all original customer details.

Step 11: Notify Assigned Designer

Node: Send Email

Send an internal notification containing:

- Lead ID.
- Customer name.
- Contact information.
- Project type.
- Budget.
- Area.
- Lead priority.

Step 12: Send Customer Confirmation

Node: Send Email

Send an acknowledgement to the customer confirming that the enquiry has been received.

The email should include:

- Customer name.
- Enquiry reference ID.
- Project type.
- Confirmation message.
- Expected follow-up information.

Step 13: Update Final Lead Status

Node: Google Sheets – Update Row

- Update the lead status to Contact Pending.
- Preserve the assignment details.
- Make the record available for the designer's follow-up.

---

4. Lead Sheet Structure

The Google Sheet will maintain the following fields:

Column| Description
lead_id| Unique lead identifier
received_at| Enquiry received timestamp
name| Customer name
email| Customer email
phone| Customer phone
project_type| Home or Office
budget_inr| Project budget in INR
area| Project location or area
assigned_designer| Responsible designer
status| Current lead status

Lead Status Lifecycle

- New
- Assigned
- Contact Pending
- Contacted
- Closed
- Error – Needs Review

---

5. Error Handling and Recovery Strategy

Node: Error Trigger

A separate error-handling workflow will monitor failures in the main workflow.

Failure scenario| Recovery strategy
Invalid customer data| Log the enquiry and alert the studio head
Duplicate enquiry| Prevent duplicate record creation
Google Sheets failure| Retry and alert the studio head
Designer notification failure| Log failure and retry notification
Customer email failure| Preserve the lead and retry confirmation
Workflow execution failure| Trigger error workflow and record execution details

Reliability Measures

1. Enable retry-on-failure for temporary service errors.
2. Preserve the original enquiry payload for recovery.
3. Use a unique lead ID for tracking.
4. Never delete a stored lead because a notification failed.
5. Alert the studio head when manual intervention is required.
6. Avoid acknowledging successful processing until the lead has been durably stored.
7. Use execution logs to investigate failures.

---

6. Expected Business Outcomes

- Faster enquiry processing.
- Reduced manual spreadsheet work.
- Consistent lead tracking.
- Correct designer allocation.
- Faster customer acknowledgement.
- Better visibility into pending enquiries.
- Improved reliability through error recovery.

7. Conclusion

The proposed n8n workflow provides a structured and reliable approach to automating lead capture for Kalpavriksha Interiors.

By combining webhook triggers, data validation, duplicate detection, conditional routing, Google Sheets integration, email notifications, and centralized error handling, the studio can manage incoming enquiries efficiently.

The design prioritizes data integrity, timely communication, scalability, and operational transparency.

End of Document
