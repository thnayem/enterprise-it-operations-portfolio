# Enterprise IT Operations Validation Register

This register identifies the evidence needed to distinguish production-related experience, reviewed guidance, reusable templates and tests actually executed. A checklist is not proof that a procedure was performed.

## Status definitions

| Status | Meaning |
|---|---|
| Production experience (descriptive) | I have supported related operational work. The public material is sanitized and does not represent an employer's complete process. |
| Lab tested | Executed in a controlled environment; date, product/version, method and observed result are recorded. |
| Reviewed | Reviewed for technical consistency, but not executed end-to-end. |
| Not yet validated | Reference material exists, but no execution evidence is recorded here. |

## Current validation register

| Area / reference | Current status | Evidence available in this portfolio | What remains before claiming validation |
|---|---|---|---|
| IP telephony and SIP references | Not yet validated in this register | Product and service reference notes | Record device/firmware or PBX version, test scenario, call-flow result and limitations |
| CCTV, NVR and storage references | Not yet validated in this register | Design and operations guidance | Record model/firmware, recording/playback/retention test and observed result |
| Monitoring with LibreNMS / Cacti | Not yet validated in this register | Monitoring setup and operations notes | Record versions, SNMP onboarding, polling/alert test and observed result |
| ERP application support and DBMS/SQL references | Production experience (descriptive) | Sanitized support and coordination topics; generic database guidance | Keep system data private; validate any lab SQL or backup/restore example independently |
| Fiber connectivity and vendor coordination | Production experience (descriptive) | Sanitized troubleshooting and coordination guidance | Do not publish provider or site evidence; document only authorized, anonymized outcomes |
| IT management and operations playbook | Reviewed reference | Reusable incident, change, problem, asset and KPI guidance | Adapt to a real organization only with its approval; illustrative targets are not actual SLA results |

## Record an executed test

For each test, capture:

- **Reference:** the page or procedure tested
- **Environment:** product, model, firmware/software version and lab context
- **Date:** execution date
- **Method:** scenario, preconditions and steps at a high level
- **Expected result:** intended service outcome
- **Observed result:** what actually happened
- **Evidence:** sanitized logs, screenshots or test notes
- **Limitations:** untested dependencies and differences from production

## Evidence and publication rules

- Never publish customer records, call detail records, camera footage, employee data, credentials, internal hostnames or private system details.
- Treat screenshots and logs as potentially sensitive; inspect before publishing.
- Separate a documented procedure from an executed test.
- A successful component check does not necessarily prove end-to-end service quality.
- Label example SLA values, RACI assignments and KPI targets as illustrative unless supported by authorized evidence.

_Last reviewed: 30 November 2026. This is a baseline register, not a claim that all listed systems or procedures have been tested._