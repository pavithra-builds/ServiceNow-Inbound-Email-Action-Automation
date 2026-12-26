# ServiceNow Inbound Email Action Automation

Automatically creates a ServiceNow incident when an email with **Password Reset** in the subject is received through Gmail.

## How it works

1. A user sends an email with "Password Reset" in the subject.
2. ServiceNow receives it through a Gmail account (IMAP).
3. An Inbound Email Action checks the subject.
4. A new incident is created, with the subject as its Short description.

## Tools used

ServiceNow, Gmail (IMAP and App Password), Inbound Email Actions, Flow Designer

## Status

- Incident creation from email: tested and working
- Assignment group: still to be verified

## Expected output

These are illustrative mockups with sample data, not screenshots.

![Email received](email-to-incident-automation/1_email_received.png)

![Incident created](email-to-incident-automation/2_incident_created.png)
