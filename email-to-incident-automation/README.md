# ServiceNow Inbound Email Actions – Automatic Incident Creation

## Overview

This hands-on demonstrates how to configure **ServiceNow Inbound Email Actions** to automatically create incidents from incoming Gmail messages.

An inbound email action processes incoming emails based on specified conditions and creates incident records in ServiceNow.

## Objective

To automate incident creation by receiving emails through Gmail and processing them using ServiceNow Inbound Email Actions.

## Implementation Steps

### 1. Gmail Email Configuration
- Created an inbound Gmail email account using IMAP.
- Configured a Gmail App Password for authentication.
- Enabled email receiving in ServiceNow.
- Verified the email connection using Email Diagnostics.

### 2. Inbound Email Action Configuration
- Created an Inbound Email Action for Password Reset requests.
- Selected **Incident** as the target table.
- Configured the Record Action to create a new incident.
- Added the condition: `Subject contains Password Reset`.
- Mapped the email subject to the Incident Short Description field.

### 3. Testing and Troubleshooting
- Sent a test email from Harsh's Gmail account.
- Identified overlapping automation in Flow Designer.
- Deactivated the overlapping Flow Designer automation during testing.
- Verified that an incident was successfully created from the incoming email.

### 4. Assignment Group Configuration
- Configured the Assignment Group field in the Inbound Email Action.
- Final assignment group mapping and record assignment still need verification.

## Expected Workflow

1. User sends an email with **Password Reset** in the subject.
2. ServiceNow receives the email through the configured Gmail account.
3. Inbound Email Action checks the email subject condition.
4. If the condition matches, ServiceNow creates a new incident.
5. The email subject is populated in the Incident Short Description.
6. Assignment Group is configured for further verification.

## Result

Successfully configured and tested automatic incident creation using ServiceNow Inbound Email Actions.

The incoming email was processed, and an incident was successfully created in ServiceNow.

**Pending:** Verify the Assignment Group field mapping and confirm that the incident is assigned to the expected group.

## Concepts Practiced

- ServiceNow Inbound Email Actions
- Email Account Configuration
- Gmail IMAP Configuration
- Gmail App Password
- Email Diagnostics
- Record Action – Create Record
- Email Subject Conditions
- Incident Table
- Field Mapping
- Flow Designer Troubleshooting
- Automated Incident Creation

## Technologies Used

- ServiceNow
- Gmail
- IMAP
- ServiceNow Inbound Email Actions
- Flow Designer
