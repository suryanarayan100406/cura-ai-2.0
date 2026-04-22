# MVP Execution Backlog (Phase 0 + Phase 1)

## Epic 1: Identity, consent, and user setup
- Story: OTP login and session lifecycle.
- Story: Patient profile setup with language preferences.
- Story: Consent capture, revocation, and audit retrieval.
- Story: Caregiver invite and role-based permissions.

## Epic 2: Upload and structuring
- Story: Web/app uploads (camera, PDF, gallery).
- Story: WhatsApp inbound processing pipeline.
- Story: OCR + document classification.
- Story: Medical entity extraction and validation UI.
- Story: Reprocessing queue for failed extraction.

## Epic 3: Unified timeline and health graph
- Story: Timeline API with source evidence links.
- Story: Timeline filters (condition/date/provider/body system).
- Story: Longitudinal trend charts for labs/vitals.
- Story: Health graph relations for conditions-medications-observations.

## Epic 4: Symptom and alerts intelligence
- Story: History-aware symptom checker with risk bands.
- Story: Doctor-share consult brief generation.
- Story: Seasonal risk rule engine by region.
- Story: Notification orchestration and dedup logic.

## Epic 5: Elderly caregiver mode
- Story: Adherence dashboard with missed-dose detection.
- Story: Inactivity and anomaly escalation rules.
- Story: Weekly caregiver digest via WhatsApp/email.

## Epic 6: Reliability and safety
- Story: End-to-end audit logs for data and AI actions.
- Story: Emergency escalation policy hooks.
- Story: PII masking in logs and analytics.
- Story: SLO dashboards and alerting.

## Definition of Done for MVP
- Core journeys work on app/web + WhatsApp.
- Timeline becomes the first screen and reflects validated records.
- Symptom checker and seasonal alerts meet safety review criteria.
- Caregiver workflows tested with pilot users.
- Security and audit controls pass internal checklist.
