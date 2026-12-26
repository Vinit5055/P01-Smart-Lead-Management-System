I built an n8n-based Smart Lead Management System to automate the journey from a new enquiry to a structured CRM record.

The goal was to reduce manual lead handling, prevent duplicate entries and make lead processing easier to monitor.

Here’s what I implemented:

- Google Forms for lead capture
- Google Apps Script to send submissions to an authenticated n8n webhook
- JavaScript-based data processing and validation
- Email and phone duplicate checks
- Google Sheets as the CRM
- Gmail notifications for new and duplicate leads
- A separate lead-status notification workflow (P01 → P02)
- Error logging to Google Sheets
- A controlled retry/recovery helper for testing

**Reported load-test results:**
- 500 input records
- 425 valid
- 75 invalid
- Among valid records: 25 duplicates and 400 unique records

I also worked on concurrent duplicate testing, where five simultaneous requests reportedly resulted in one record in the staging sheet.

This project taught me that automation is not just about connecting nodes. Data validation, duplicate prevention, error visibility, testing and clear recovery boundaries matter just as much.

A note on scope: this is a workflow-automation prototype using Google Sheets, not an enterprise-grade CRM. Actual production rollback and full production recovery are not yet verified.

I’m preparing a short screen-recorded demo to walk through the workflow.

#n8n #Automation #WorkflowAutomation #AIAutomation #GoogleSheets #Webhooks #NoCode
