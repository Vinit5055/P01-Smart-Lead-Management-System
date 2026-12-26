# Case Study: Building an Automated Lead Management System with n8n

## Overview

I built **P01 – Smart Lead Management System**, a workflow-automation prototype designed to reduce manual lead handling and improve the reliability of lead intake.

The system connects Google Forms, Google Apps Script, n8n, Google Sheets and Gmail to capture, validate, deduplicate and manage incoming leads.

## The problem

When enquiries are handled manually, teams can face:
- Repeated data entry and duplicate records.
- Incomplete or incorrectly formatted contact details.
- Delayed notifications after a new enquiry.
- Limited visibility when a lead's status changes.
- Poor visibility into workflow errors.

## The solution

I designed an automated flow:

**Google Form → Form Responses Sheet → Google Apps Script → Authenticated n8n Webhook → Processing & Validation → Duplicate Checks → Google Sheets CRM → Notifications**

The system also includes separate workflows for lead-status notifications, error logging and controlled retry/recovery practice.

## Key implementation details

### 1. Lead capture and integration
Google Forms collects lead information. An Apps Script form-submit trigger forwards the submission to an n8n webhook using HTTP POST and Header Authentication.

### 2. Data processing and validation
n8n maps and normalizes incoming fields, then checks required information and email/phone formats. Phone checks validate format and length—not whether a number is active or reachable.

### 3. Duplicate protection
The workflow checks email and phone duplicate logic, with same-batch and sequential test scenarios. Duplicate leads are routed away from the normal CRM append path.

### 4. CRM operations
Valid unique leads are stored in a Google Sheets CRM. The project also includes lead update functionality.

### 5. Notifications and status updates
Configured Gmail notifications cover new leads and duplicate handling. A separate status-update workflow invokes P02 for status-change notifications and updates notification metadata in the CRM.

### 6. Error logging and controlled recovery practice
The main error workflow logs error information to Google Sheets. A separate retry helper was exercised in a controlled test setup. This does not establish full production recovery for every CRM operation.

## Testing results

The project documentation consolidates the following reported results:

- **500 input records:** 425 valid and 75 invalid.
- Among valid records: **25 duplicates** and **400 unique** records were reported.
- **Concurrent duplicate test:** five simultaneous requests reportedly resulted in one record in the staging sheet.
- Email and phone duplicate checks, international phone-format validation, CRM operations, notifications, status integration and error logging were reported tested or completed.

These are reported project results; tests were not rerun while preparing this case study. The supplied load-test execution screenshot showed five successful executions, not the full 500-record run.

## What I learned

- How to design a multi-step n8n workflow around a real business process.
- How webhooks and Apps Script connect separate systems.
- Why input normalization and validation should happen before CRM writes.
- Why duplicate prevention needs more than a simple single-record lookup.
- How to separate lead capture, CRM updates, notifications and error logging into manageable workflows.
- Why test evidence and honest limitations matter when presenting automation projects.

## Current limitations and next improvements

This is a practical prototype, not an enterprise CRM. Google Sheets is not a production-grade relational database for high-volume, multi-user workloads. Actual production rollback and full production recovery remain unverified.

Potential next improvements include a database-backed CRM, role-based access, lead assignment, follow-up scheduling, activity history, reporting, and production-grade retry/idempotency/dead-letter handling.

## Demo

**Demo video:** `[Add demo video URL]`

## Links

- GitHub repository: `[Add repository URL]`
- LinkedIn: https://www.linkedin.com/in/vinit-bhandari-138550320/

---

**The main takeaway:** I didn't just connect a form to a spreadsheet. I built and tested a multi-workflow lead-management prototype with validation, duplicate protection, CRM operations, notifications and operational logging—and documented what is and isn't verified.
