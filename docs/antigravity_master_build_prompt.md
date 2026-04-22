# Antigravity Master Build Prompt (Detailed)

Use this prompt with your product/engineering AI builder to generate a production-grade system.

---

## Prompt: Build Antigravity Health Graph Platform

You are a principal product architect and staff engineer. Build **Antigravity**, an India-first, patient-owned **Health Graph Platform** across web, mobile, and WhatsApp.

### 1) Core objective
Create a unified, longitudinal health timeline where users can upload prescriptions, lab reports, doctor notes, voice conversations, and wearable data. The system should auto-structure records, provide safe AI guidance, and support preventive wellness.

### 2) Non-negotiable product requirements
1. **First-page hero feature must be:** Unified Health Timeline & Health Graph.
2. Must include:
   - Seasonal Health Alerts
   - AI Second Opinion (assistive, not definitive)
   - History-aware Symptom Checker
   - Voice Health Assistant
   - Elderly Caregiver Mode
3. Must support upload sources:
   - WhatsApp (priority)
   - Mobile app
   - Web app
4. Must support smart bands without Google Play dependencies.
5. Should support ad placements in idle WhatsApp flows **without impacting safety-critical communications**.

### 3) Target users and personas
- Patients managing chronic or episodic conditions.
- Elderly users and their caregivers.
- Urban and semi-urban users with mixed digital literacy.
- Multilingual users who prefer voice + WhatsApp workflows.

### 4) Platforms and channels
- Web app: Next.js + TypeScript.
- Mobile app: React Native (or Flutter equivalent).
- WhatsApp channel: WhatsApp Business API + bot orchestration.
- Backend: modular services with API gateway.

### 5) End-to-end user journeys
#### Journey A: Onboarding
- Mobile/WhatsApp OTP login.
- Consent screen for data processing and sharing.
- Profile setup: age, sex, language, known conditions, allergies.

#### Journey B: Upload and structuring
- User uploads via WhatsApp/app/web.
- System runs OCR + medical entity extraction.
- User confirms extracted entities (medicine, dose, date, diagnosis, tests).
- Record appears in timeline and health graph.

#### Journey C: Symptom triage
- User enters symptom by text/voice/chat.
- System uses medical history + meds + allergies.
- Provides triage band: self-care, consult, urgent, emergency.
- Generates doctor-share brief.

#### Journey D: Elderly monitoring
- Caregiver invited with role-based permissions.
- Receives missed medication, abnormal vitals, and inactivity alerts.
- Sees weekly summaries and escalation suggestions.

### 6) Functional modules to implement
1. Identity, authentication, and role-based access.
2. Consent and audit service.
3. Upload ingestion service (image/pdf/audio/text).
4. OCR + NLP extraction pipeline.
5. Health Graph data service.
6. Timeline query and rendering API.
7. Symptom checker service (history-aware).
8. Seasonal alerts rules engine.
9. AI second opinion service with guideline grounding.
10. Voice assistant (ASR/TTS + multilingual intent handling).
11. Caregiver mode permissions and dashboards.
12. Wearable integrations with BLE adapters.
13. Notification orchestrator (WhatsApp/push/SMS/email).
14. Ads policy engine for non-disruptive placement.

### 7) Canonical data model (FHIR-inspired)
Define and implement entities and relations for:
- Patient
- Encounter
- Condition
- Observation (labs + vitals + wearable)
- Medication + adherence
- Allergy
- Procedure
- CarePlan
- SymptomEpisode
- Consent
- AuditEvent
- AlertEvent
- Attachment (source evidence)

### 8) AI behavior and safety constraints
- AI outputs must include confidence and rationale summary.
- Never present as final diagnosis.
- Must show escalation guidance for emergency red flags.
- Must enforce medication conflict checks where data exists.
- Must log all AI outputs for auditability.
- Must include explainability traces for critical recommendations.

### 9) WhatsApp-first design requirements
- Support upload of photo, PDF, audio, and text.
- Auto-acknowledge uploads and return processing status.
- Ask smart follow-up questions when fields are missing.
- Enable one-tap “confirm/correct” loops.
- Support low-literacy interactions using quick replies and voice notes.

### 10) Wearable and device integration
- Implement BLE ingestion abstraction layer.
- Add pluggable adapters for vendor SDKs.
- Sync vitals and activity with offline retry and deduplication.
- Detect anomalies with configurable thresholds by profile.

### 11) Security, privacy, and compliance
- Encrypt all data in transit and at rest.
- Maintain strict audit logs for access and AI actions.
- Implement least-privilege RBAC and caregiver scoping.
- Ensure consent revocation and data export/delete workflows.
- PII minimization in logs and analytics.

### 12) Observability and reliability
- Add centralized logging, tracing, and metrics.
- Build idempotent ingestion and retry-safe queues.
- Define SLOs for upload-to-timeline latency and alert delivery.
- Add dead-letter queue workflows for failed extraction tasks.

### 13) Analytics and success metrics
Track:
- D1/D7/D30 retention.
- Upload channel split (WhatsApp/app/web).
- OCR/extraction precision-recall.
- Symptom triage safety outcomes.
- Alert engagement and false-positive rate.
- Caregiver adoption and adherence lift.

### 14) Release plan
- Phase 0: foundations and baseline ingestion.
- Phase 1: MVP with timeline + WhatsApp + symptom checker + alerts + caregiver.
- Phase 2: second opinion + voice + wearable adapters.
- Phase 3: provider ecosystem + analytics + advanced prevention.

### 15) Deliverables expected from this build
1. System architecture diagram (logical + deployment views).
2. API spec (OpenAPI) and event contracts.
3. Database schema and migration plan.
4. Frontend IA and component map.
5. AI pipelines and guardrail definitions.
6. Test strategy (unit/integration/e2e/safety).
7. Launch checklist and rollback strategy.

### 16) Output format
Return output in sections:
1. Product blueprint
2. Technical architecture
3. Data contracts
4. AI safety guardrails
5. API definitions
6. Milestone plan by sprint
7. Risks + mitigations
8. MVP backlog with story points

---

## Usage note
Use this prompt together with:
- `docs/antigravity_health_platform_plan.md`
- `docs/phases/phase-0-foundations.md`
- `docs/phases/phase-1-mvp-launch.md`
- `docs/phases/phase-2-intelligence-expansion.md`
- `docs/phases/phase-3-scale-ecosystem.md`
