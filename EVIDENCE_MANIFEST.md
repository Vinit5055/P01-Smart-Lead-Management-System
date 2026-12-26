# Evidence Manifest – P01

This folder is intended for sanitized screenshots only. Do not upload raw customer data, credentials, secrets, private email addresses, phone numbers, or live webhook URLs.

Suggested evidence groups:
1. `01-lead-capture/` – Google Form and successful webhook execution.
2. `02-validation/` – valid lead and invalid phone/field validation.
3. `03-duplicate-protection/` – duplicate email/phone and unique lead routing.
4. `04-crm/` – unique lead append and status update.
5. `05-notifications/` – new-lead, duplicate and P02 status notification evidence.
6. `06-error-handling/` – error logging and controlled retry helper.
7. `07-load-concurrency/` – load-test and concurrency evidence.
8. `08-demo/` – add demo video link in README; do not commit large raw video unless desired.

Evidence labels:
- `screenshot` = visible screenshot evidence.
- `execution` = n8n execution evidence.
- `reported` = result recorded in project documentation / owner report, not independently rerun for this portfolio pack.
- `not-verified` = do not present as completed.

Known boundaries:
- Actual production rollback drill: Not verified.
- Full production recovery: Not verified.
- Retry Recovery Helper: controlled/test-oriented; production recovery for every CRM operation not established.
- Phone validation: format/length only, not reachability.
