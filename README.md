# Customer Follow-up & Feedback Automation

## Project Overview

This project demonstrates an automated customer follow-up and feedback management system built using **n8n, Google Sheets, Gmail and n8n Forms**.

The solution automates customer communication after support tickets are resolved, collects customer feedback and stores responses in Google Sheets for future reference.

The project consists of two connected workflows that work together to streamline the customer support follow-up process.

## Business Problem

Customer support teams need to communicate with customers after resolving their support requests and collect feedback to evaluate service quality.

When these activities are handled manually, follow-ups may be delayed or missed, feedback may be difficult to organise, and customers may receive duplicate emails.

This automation addresses these challenges by coordinating follow-up communication and feedback collection.

## Project Objectives

- Automatically detect when a support ticket is marked as resolved.
- Send personalised follow-up emails to customers.
- Provide customers with a feedback form link.
- Capture and store feedback submissions in Google Sheets.
- Prevent duplicate follow-up emails for the same ticket.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| n8n | Workflow automation and integration |
| Google Sheets | Support ticket tracking and feedback storage |
| Gmail | Automated customer follow-up emails |
| n8n Forms | Customer feedback collection |

## Workflow Architecture

The project consists of two separate workflows connected through the feedback form URL and Ticket ID.

### Workflow 1: Customer Follow-up Automation

**Process:**

1. **Google Sheets Trigger:** Monitors the support ticket worksheet for row updates.
2. **IF Node:** Checks whether the ticket status is `Resolved` and the `Follow-up Sent` field is empty.
3. **Gmail:** Sends a personalised email containing the customer's name, ticket ID and feedback form link.
4. **Google Sheets Update Row:** Updates the corresponding ticket record by setting `Follow-up Sent` to `Yes`.

### Workflow 2: Customer Feedback Collection

**Process:**

1. **n8n Form Trigger:** Displays the customer feedback form and captures submitted responses.
2. **Google Sheets Append Row:** Stores the submitted feedback in the `Customer Feedback` worksheet.

The Ticket ID allows the support team to associate each feedback submission with its original support ticket.

## Duplicate Email Prevention

A `Follow-up Sent` column is used to track whether a follow-up email has already been sent.

Before sending an email, the IF node evaluates two conditions:

- Ticket Status must equal `Resolved`.
- Follow-up Sent must be empty.

Both conditions must be true for the workflow to proceed.

After the email is sent, Google Sheets updates the corresponding ticket row to `Yes`. This prevents subsequent updates to the same ticket from triggering another follow-up email.

## Customer Feedback Form

The feedback form collects the following information:

- Ticket ID
- Customer Name
- Customer Email
- Whether the issue was resolved
- Customer support rating
- Additional comments

Submitted responses are automatically recorded in the Customer Feedback worksheet, together with the submission date.

## Testing and Results

The workflows were tested using sample support tickets and customer feedback submissions.

Testing confirmed that:

- Resolved tickets triggered personalised follow-up emails.
- Customer information was dynamically populated in email messages.
- The feedback form successfully captured customer responses.
- Feedback submissions were recorded in Google Sheets.
- The follow-up status was updated after sending.
- Tickets already marked as followed up were prevented from triggering duplicate emails.

## Skills Demonstrated

- Workflow automation using n8n
- Google Sheets integration
- Gmail automation
- Conditional logic and IF nodes
- Form creation and data collection
- Dynamic expressions and data mapping
- Customer support process automation
- Workflow testing and troubleshooting

## Project Outcome

The completed solution demonstrates how automation can streamline customer support follow-ups, improve feedback collection and maintain organised support records.

It also demonstrates the practical application of workflow logic, application integration and data management to solve a real-world business process challenge.

---

**Project Type:** Practical Automation Project  
**Automation Platform:** n8n
