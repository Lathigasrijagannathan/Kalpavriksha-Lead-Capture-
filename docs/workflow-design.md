Kalpavriksha Interiors – Automated Lead Capture Workflow

Project: Lead Capture and Designer Assignment Automation
Business: Kalpavriksha Interiors
Location: Chennai, Tamil Nadu, India
Automation Platform: n8n
Document: Workflow Architecture and Technical Design
Version: 1.0

---

1. Project Overview

Kalpavriksha Interiors is an interior design studio specializing in residential and commercial interior projects in Chennai.

Currently, website enquiries are manually transferred into spreadsheets. This process can result in delayed responses, missed enquiries, duplicate records, and inefficient lead allocation.

This project proposes an automated lead capture workflow using n8n to collect, validate, store, route, and respond to customer enquiries.

The workflow ensures that every valid enquiry is recorded before notification activities begin and that failures are logged for recovery.

2. Project Objectives

- Automatically capture website enquiries through a webhook.
- Validate and standardize incoming customer information.
- Generate a unique identifier for every lead.
- Detect duplicate enquiries.
- Store customer records in Google Sheets.
- Route Home and Office projects to the appropriate design team.
- Classify leads using predefined budget bands.
- Notify the assigned designer.
- Send an acknowledgement email to the customer.
- Handle failures through retries, error logging, and administrative alerts.

3. Workflow Architecture

The following Mermaid flowchart illustrates the complete proposed automation architecture, including the trigger, processing steps, decision branches, outputs, and error paths.

flowchart TD
    A(["Website Enquiry Form Submission"]) --> B["Webhook Node: Receive POST Request"]
    B --> C["Edit Fields Node: Normalize Customer Data"]
    C --> D["Code Node: Generate Lead ID and Timestamp"]
    D --> E{"IF Node: Validate Required Fields"}

    E -->|Invalid| F["Google Sheets: Record Invalid Enquiry"]
    F --> G["Send Email: Alert Studio Head"]
    G --> H(["Manual Review Required"])

    E -->|Valid| I["Google Sheets: Search Existing Leads"]
    I --> J{"IF Node: Duplicate Lead?"}

    J -->|Yes| K["Flag Existing Lead for Review"]
    K --> L(["Duplicate Handling Complete"])

    J -->|No| M["Google Sheets: Append New Lead"]
    M --> N{"Switch Node: Project Type"}

    N -->|Home| O["Home Design Team"]
    N -->|Office| P["Office Design Team"]

    O --> Q{"Switch Node: Budget Band"}
    P --> Q

    Q -->|Basic| R["Basic Priority"]
    Q -->|Standard| S["Standard Priority"]
    Q -->|Premium| T["Premium Priority"]

    R --> U["Edit Fields: Assign Designer"]
    S --> U
    T --> U

    U --> V["Google Sheets: Update Designer Assignment"]
    V --> W["Send Email: Designer Notification"]
    W --> X["Send Email: Customer Confirmation"]
    X --> Y["Google Sheets: Update Lead Status"]
    Y --> Z(["Lead Successfully Processed"])

    B -.-> AA["Error Trigger Workflow"]
    M -.-> AA
    V -.-> AA
    W -.-> AA
    X -.-> AA

    AA --> AB["Log Execution Error"]
    AB --> AC["Retry Temporary Failures"]
    AC --> AD["Alert Studio Head if Unresolved"]
    AD --> AE(["Manual Recovery Required"])

4. Detailed Workflow Implementation Plan

Step 1: Website Enquiry Trigger

n8n Node: Webhook

- Receive new website enquiry submissions.
- Use HTTP POST as the incoming request method.
- Capture customer details and project requirements.
- Pass the received data to the next processing stage.

Step 2: Data Normalization

n8n Node: Edit Fields (Set)

- Standardize incoming field names.
- Trim unnecessary spaces.
- Normalize email formatting.
- Prepare consistent customer data.
- Preserve the original enquiry information for troubleshooting.

Step 3: Unique Lead Identification

n8n Node: Code

- Generate a unique lead identifier.
- Record the enquiry timestamp.
- Prepare the structured lead record.
- Use the lead identifier for tracking and recovery.

Step 4: Data Validation

n8n Node: IF

Validate the following fields:

- Customer name must not be empty.
- Email must follow a valid email format.
- Phone number must be valid.
- Project type must be Home or Office.
- Budget must be a positive numeric value.
- Area must be provided.

Invalid enquiries are recorded separately and reported to the studio head for manual review.

Step 5: Duplicate Detection

n8n Nodes: Google Sheets and IF

- Search existing lead records.
- Compare stable enquiry identifiers where available.
- Identify repeated submissions.
- Prevent duplicate lead creation.
- Flag potential duplicates for manual review.

Step 6: Lead Storage

n8n Node: Google Sheets – Append Row

Store every valid new enquiry immediately after validation and duplicate checking.

The initial lead status is set to New.

This ensures that customer data is stored before designer notification and customer email operations begin.

Step 7: Project Type Routing

n8n Node: Switch

Two project categories are supported.

Home Projects

- Route to the residential interior design team.
- Select an available home designer.

Office Projects

- Route to the commercial interior design team.
- Select an available office designer.

Step 8: Budget Classification

n8n Node: Switch

The project budget is classified into three predefined bands.

Budget Range (INR)| Category
Below ₹5,00,000| Basic
₹5,00,000–₹15,00,000| Standard
Above ₹15,00,000| Premium

The budget category is used together with project type to support appropriate designer assignment and lead prioritization.

Step 9: Designer Assignment

n8n Node: Edit Fields (Set)

- Select the appropriate designer using configurable assignment rules.
- Record the designer name.
- Preserve the project category and budget band.
- Prepare the assignment notification details.

Designer names and availability must be configured using the studio's actual team information.

Step 10: Update Lead Assignment

n8n Node: Google Sheets – Update Row

Update the existing lead record with:

- Assigned designer.
- Project category.
- Budget classification.
- Current lead status.

Change the status from New to Assigned.

Step 11: Designer Notification

n8n Node: Send Email

Send an internal notification to the assigned designer.

The notification includes:

- Lead ID.
- Customer name.
- Email address.
- Phone number.
- Project type.
- Budget.
- Project area.
- Lead priority.

Step 12: Customer Confirmation

n8n Node: Send Email

Send an acknowledgement email to the customer confirming successful receipt of the enquiry.

The confirmation includes:

- Customer name.
- Enquiry reference ID.
- Project category.
- Acknowledgement message.
- Expected follow-up information.

Step 13: Final Lead Status Update

n8n Node: Google Sheets – Update Row

After successful notification and confirmation:

- Update the lead status to Contact Pending.
- Preserve all customer information.
- Preserve designer assignment details.
- Make the lead available for follow-up.

5. Lead Sheet Design

The Google Sheet acts as the central lead management record.

Column| Purpose
lead_id| Unique lead identifier
received_at| Date and time of enquiry
name| Customer full name
email| Customer email address
phone| Customer contact number
project_type| Home or Office
budget_inr| Project budget in INR
area| Project location
assigned_designer| Responsible designer
status| Current lead status

Lead Status Lifecycle

- New
- Assigned
- Contact Pending
- Contacted
- Closed
- Error – Needs Review

6. Budget-Based Routing Strategy

The workflow combines project type and budget category to support intelligent lead assignment.

Project Type| Budget Category| Assignment
Home| Basic| Available Home Designer
Home| Standard| Available Home Designer
Home| Premium| Available Home Designer
Office| Basic| Available Office Designer
Office| Standard| Available Office Designer
Office| Premium| Available Office Designer

Actual designer assignment and workload balancing will use configurable team availability rules.

7. Error Handling and Recovery

n8n Node: Error Trigger

A separate error-handling workflow is planned to monitor failures in the main automation.

Error Scenarios

Error| Recovery Strategy
Invalid customer information| Log the enquiry and alert the studio head
Duplicate submission| Flag the existing record
Google Sheets failure| Retry and preserve the original enquiry
Designer email failure| Log and retry notification
Customer email failure| Keep the lead stored and retry confirmation
Workflow execution failure| Record execution details and notify the studio head

Reliability Measures

1. Configure retry-on-failure for temporary service errors.
2. Preserve the original webhook payload.
3. Use unique lead IDs for tracking.
4. Never delete a successfully stored lead because an email operation fails.
5. Record failed execution details for troubleshooting.
6. Notify the studio head when automated recovery is unsuccessful.
7. Prevent repeated processing from creating duplicate lead records.
8. Use separate error-handling logic for the main workflow.

8. Expected Outputs

The completed automation is expected to produce the following outputs:

Output 1 – Lead Record

Every valid enquiry is saved in the lead sheet with a unique lead ID.

Output 2 – Designer Assignment

Each lead is routed according to project type and budget category.

Output 3 – Designer Notification

The assigned designer receives an internal email containing the enquiry details.

Output 4 – Customer Confirmation

The customer receives an acknowledgement email.

Output 5 – Error Report

Unresolved failures are logged and reported to the studio head.

9. Security and Data Protection

- Use secure credential storage for email and Google Sheets integrations.
- Avoid exposing API keys or authentication tokens.
- Restrict access to customer information.
- Validate incoming webhook data.
- Use HTTPS for webhook communication.
- Keep execution logs free of unnecessary sensitive customer information.

10. Expected Business Benefits

- Reduced manual data entry.
- Faster customer response times.
- Improved lead tracking.
- More efficient designer allocation.
- Fewer missed enquiries.
- Better visibility into pending projects.
- Improved operational reliability.
- Easier future integration with CRM systems.

11. Conclusion

The proposed Kalpavriksha Interiors lead capture workflow provides a structured approach to automating website enquiries using n8n.

By combining webhook-based lead collection, data validation, duplicate detection, conditional routing, Google Sheets integration, email notifications, and error recovery, the design establishes a reliable foundation for lead management.

The architecture prioritizes data integrity, customer communication, operational transparency, and scalability.

Document Status: Workflow Design Completed
Implementation Status: Proposed – Pending Automation Configuration

---

End of Document
