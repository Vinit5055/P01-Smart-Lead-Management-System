# P01 – Smart Lead Management System

An n8n-based lead-management automation prototype that captures Google Form submissions, validates lead data, detects duplicates, stores eligible unique leads in a Google Sheets CRM, and supports notifications and lead-status updates.

> **Project positioning:** This is a practical workflow-automation and lead-management CRM prototype. It is not presented as an enterprise-grade CRM or a fully verified disaster-recovery platform.

## Business problem

Manual lead handling can create repeated data entry, duplicate records, invalid contact details, delayed notifications, and poor visibility into lead status. P01 demonstrates how these steps can be orchestrated through an automated workflow.

## What the system does

- Captures enquiries through Google Forms.
- Uses Google Apps Script to forward form submissions to an authenticated n8n webhook.
- Normalizes and validates incoming lead data.
- Checks for duplicate leads using email and phone logic, including same-batch and sequential scenarios.
- Routes valid unique leads into a Google Sheets CRM.
- Routes duplicate leads to duplicate-handling/alert logic rather than the normal new-record append path.
- Sends configured new-lead and duplicate notifications.
- Supports lead-status updates through a separate workflow that invokes P02 status notifications.
- Logs workflow errors to Google Sheets.
- Includes a separate controlled retry/recovery helper used for testing.

## High-level architecture

```text
Google Form
    |
    v
Form Responses Sheet
    |
    v
Google Apps Script (On form submit)
    |
    v
n8n P01 Webhook (POST + Header Auth)
    |
    v
Field Mapping / JavaScript Processing
    |
    v
Validation
    |--------------------------|
    |                          |
 Invalid                    Valid
    |                          |
 Routed away                  v
 from valid CRM path      Duplicate Checks
                               |
                     |---------|---------|
                     |                   |
                  Duplicate            Unique
                     |                   |
              Duplicate Handling    Google Sheets CRM
                                         |
                                  New-lead notification

Separate supporting path:
Google Sheets status change → P01 Lead Status Update System → P02 Notification

Operations:
P01 Error Logging & Alert Workflow → Google Sheets Error Log
P01 Retry Recovery Helper → controlled test workflow
```

The diagram is a portfolio-level view. The live n8n canvases remain authoritative for exact node-level wiring. The invalid branch is shown only as routing away from valid CRM insertion; its exact terminal action is not claimed here.

## Technology stack

| Technology | Purpose |
|---|---|
| n8n Desktop | Workflow orchestration |
| Google Forms | Lead capture |
| Google Sheets | Form response storage and CRM |
| Google Apps Script | Form-submit integration |
| Webhooks + Header Auth | Authenticated data intake |
| JavaScript | Data normalization, validation and duplicate logic |
| Gmail | Lead, duplicate and status notifications |
| ngrok | Public tunnel during local development/testing |

## Validation and duplicate protection

The workflow validates required fields and checks email and phone formats. Phone normalization supports international-style input. **Phone validation checks format and length only; it does not establish that a phone number is assigned, active, or reachable.**

The project history records:
- Email duplicate detection.
- Phone duplicate detection (owner-confirmed as tested).
- Same-batch and sequential duplicate checks.
- Concurrent duplicate testing (reported five simultaneous requests resulted in one record in the staging sheet).

Duplicate leads are routed away from the normal new-record append path.

## CRM and notifications

Google Sheets is used as the CRM store for this prototype. Core create/update operations were reported complete.

The lead-status update path uses a Google Sheets Trigger, checks for a status change, and invokes P02 – Lead Status Update Notification. A successful P02 execution and CRM notification metadata update (`Notification Sent` and timestamp) were observed/reported.

New-lead and duplicate Gmail notifications were reported successful in earlier tests. The Gmail alert node inside the main error-logging workflow is intentionally deactivated; this is a deliberate configuration choice, not a claim of an active error-email alert.

## Testing summary

The following figures are **reported project test results**, consolidated from project documentation and owner-provided evidence. Tests were not rerun during preparation of this portfolio pack.

| Test | Reported result / status |
|---|---|
| Form-to-webhook capture | Reported passed |
| Header authentication | Reported passed |
| Valid/invalid lead processing | Reported passed |
| Email duplicate detection | Reported passed |
| Phone duplicate detection | Owner-confirmed tested |
| International phone format validation | Owner-confirmed tested |
| Same-batch / sequential / concurrent duplicate checks | Reported passed |
| CRM create/update | Reported complete |
| New-lead and duplicate notifications | Reported passed |
| P01 → P02 status notification integration | Successful execution reported; CRM notification metadata observed |
| Error logging to Google Sheets | Tested |
| Retry Recovery Helper | Controlled test completed; not proof of full production recovery |
| Load test | 500 inputs reported: 425 valid, 75 invalid; among valid inputs, 25 duplicates and 400 unique |
| Concurrent test | Five simultaneous requests reportedly resulted in one record in staging |

### Known boundaries

- Actual production rollback drill: **Not verified**.
- Full production recovery: **Not verified**.
- The retry helper is a controlled/test-oriented helper; production recovery for every CRM operation is not established.
- Google Sheets is suitable for this prototype but is not a production-grade relational database for high-volume, multi-user CRM workloads.
- The load-test totals are reported project results; the supplied execution screenshot showed five successful executions, not the complete 500-record run.
- The architecture diagram is a high-level portfolio view, not a substitute for a live node-by-node canvas audit.

## Security and privacy

Before publishing screenshots or workflow exports:
- Remove or blur API keys, Header Auth values, OAuth tokens, Gmail addresses if private, phone numbers, email addresses, and real lead/customer data.
- Do not publish credential exports or secret values.
- Do not publish a live webhook URL or temporary ngrok endpoint.
- Workflow JSON exports do not include CRM rows, OAuth secrets, or complete execution history, but may still contain internal identifiers and configuration details. Review and sanitize before sharing.

## Demo

**Demo video:** `[Add your demo video URL]`

Suggested demo sequence:
1. Submit a sample lead through Google Forms.
2. Show the n8n execution and validation path.
3. Show the unique lead in the CRM.
4. Submit a duplicate and show duplicate handling.
5. Show a lead-status change and P02 notification metadata.
6. Briefly show error logging and the controlled retry helper.
7. Close with the testing summary and known limitations.

Use dummy data only in the public demo.

## Project documentation

- `docs/P01_Final_Master_Documentation_v2.pdf`
- `docs/P01_Final_Master_Documentation_v2.docx`
- `docs/P01_Reconciled_Architecture_Diagram.png`

## Author

Vinit Bhandari
AI Automation / n8n Workflow Automation  
LinkedIn https://www.linkedin.com/in/vinit-bhandari-138550320/

---

*Prepared from the project's consolidated documentation and owner-provided test evidence. Reported results are labelled as reported; unverified production recovery capabilities are not represented as complete.*
