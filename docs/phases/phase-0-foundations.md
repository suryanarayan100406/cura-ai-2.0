# Phase 0 — Foundations (4-6 weeks)

## Goal
Establish the secure, compliant technical base required to support medical data ingestion, structuring, and user access across app, web, and WhatsApp channels.

## Primary deliverables
1. Identity and authentication (mobile OTP + device trust).
2. Consent and data sharing controls (patient-owned access rules).
3. Core patient profile and health graph schema v0.
4. Secure storage for files (prescriptions, labs, discharge summaries, audio notes).
5. Basic upload flows (web/app camera + file upload).
6. Baseline OCR + document classification pipeline.

## Product scope
- User signup/login and profile creation.
- Add known conditions, allergies, medications manually.
- Upload health documents and view raw document list.
- Basic extraction preview and correction UI.

## Engineering scope
### Backend
- Auth service with JWT/session lifecycle.
- Consent service (granular read/write/share permissions).
- Upload ingestion API (multipart, image preprocessing, virus scanning).
- Document storage and metadata index.

### Data
- Canonical schema for patient, encounter, medication, lab, allergy.
- Versioned extraction objects (raw OCR text + structured JSON).
- Audit logs for all data access operations.

### Frontend
- Onboarding wizard.
- Upload center with scan/import options.
- Document review queue with extraction validation.

## AI/ML scope
- OCR model setup (printed + handwritten resilience).
- Document type classification (prescription, lab report, invoice, discharge note).
- Entity extraction v0 (doctor name, date, medicine, dosage, test names).

## Compliance and safety checklist
- Encryption in transit and at rest.
- PII masking in internal logs.
- Consent capture before ingestion.
- Emergency disclaimer and support links.

## Milestones
- Week 1: schema + auth + storage scaffold.
- Week 2: upload APIs + frontend upload UX.
- Week 3: OCR/classification pipeline + validation queue.
- Week 4: consent/audit + hardening.
- Week 5-6: QA, security review, pilot readiness.

## Exit criteria
- User can sign up, upload documents, and view extracted fields.
- Consent and audit trail functional for all core actions.
- Extraction accuracy sufficient for pilot feedback loop.
