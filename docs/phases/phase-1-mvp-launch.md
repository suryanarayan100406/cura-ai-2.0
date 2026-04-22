# Phase 1 — MVP Launch (8-12 weeks)

## Goal
Ship the first usable product with strong day-to-day value, centered around the Unified Health Timeline and WhatsApp-first ingestion.

## Primary deliverables
1. First-page **Unified Health Timeline & Health Graph**.
2. WhatsApp upload bot with guided extraction confirmation.
3. History-aware symptom checker v1.
4. Seasonal health alerts v1.
5. Elderly caregiver mode v1.

## Product scope
### Unified Timeline (hero feature)
- Timeline cards for diagnosis, medication, tests, symptoms, and consult notes.
- Filters by body system, condition, and date.
- Every card linked to source evidence.

### WhatsApp-first ingestion
- Inbound file/audio/image handling via WhatsApp Business API.
- Auto-reply prompts to collect missing metadata.
- User validation loop to confirm extracted fields.

### History-aware symptom checker
- Context-aware triage using known conditions, medications, allergies, and prior episodes.
- Output levels: self-care, schedule consult, urgent care, emergency.
- Shareable pre-consult summary.

### Seasonal alerts
- Regional heat/AQI/pollen/monsoon risk signals.
- Personalized adjustments based on patient profile.
- Push + WhatsApp delivery with actionable guidance.

### Elderly caregiver mode
- Invite caregiver roles with configurable permissions.
- Medication adherence and missed-check alerts.
- Weekly health digest for caregivers.

## Engineering scope
- Timeline query service optimized for longitudinal records.
- Notifications service with deduplication and escalation rules.
- WhatsApp message orchestrator and retry queue.
- Rule engine for triage and seasonal alert triggers.

## Metrics for MVP success
- Time to upload and structure record.
- % records ingested via WhatsApp.
- Symptom checker completion rate.
- Alert engagement and opt-out rate.
- Caregiver mode activation rate.

## Milestones
- Sprint 1-2: timeline and source-linking data contracts.
- Sprint 3-4: WhatsApp ingestion + extraction QA loop.
- Sprint 5: symptom checker v1 + triage engine.
- Sprint 6: seasonal alerts + caregiver dashboards.
- Sprint 7-8: stabilization, pilot rollout, analytics.

## Exit criteria
- Core MVP available on app/web and WhatsApp.
- Users can maintain a longitudinal timeline with validated records.
- At least one closed-loop caregiver workflow operational.
