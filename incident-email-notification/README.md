# Incident Email Notification

## Business Requirement
When an Incident is created (New) or updated to Resolved, ServiceNow should generate an email notification.

## Configuration
- **Table:** Incident
- **Notification:** Server Issue Incident Created
- **Trigger:** Record inserted or updated
- **Condition:** State is New OR Resolved
- **Email Template:** Incident Template

## Hands-on
1. Created a test incident: DB Server Down.
2. Assigned it to a test user.
3. Resolved incident INC0010030.
4. Checked System Logs → Emails.

## Expected Output
The email was generated successfully and appeared as send-ready in System Logs – Emails.

**Result:** Email notification worked successfully.
