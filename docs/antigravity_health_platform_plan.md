# Antigravity Health Graph Platform — Phase 1 Plan

## 1) Product vision
Build a **unified, patient-owned health graph** for India-first users, where records from doctors, prescriptions, lab reports, WhatsApp messages, app uploads, and wearable health bands are converted into a clean longitudinal timeline and actionable wellness insights.

## 2) North-star outcomes
1. Every user can upload any health artifact in under 30 seconds.
2. 90%+ records auto-structured with minimal manual correction.
3. Users receive proactive, personalized wellness nudges.
4. Caregivers can safely monitor elderly family members.
5. Platform works across web, Android, iOS, and WhatsApp-first workflows.

## 3) MVP scope (what to build first)

### First-page hero feature (must stay first)
**Feature 1: Unified Health Timeline & Health Graph**
- The first screen shows a life-long timeline with cards for diagnosis, meds, tests, procedures, vitals, and doctor conversations.
- Each card links back to source evidence (PDF/image/audio/WhatsApp message).
- User can filter by condition, provider, time range, and body system.

### Mandatory feature set
2. **Seasonal Health Alerts**
   - Geo-aware alerts for heat waves, AQI spikes, pollen, monsoon infections, dengue/chikungunya risk, dehydration risk.
   - Personalized based on age, conditions, meds, and past episodes.

3. **AI Second Opinion (decision support, not replacement)**
   - Summarizes current diagnosis/treatment options.
   - Surfaces guideline-based alternatives and red flags to discuss with clinician.
   - Requires user confirmation and doctor disclaimer flow.

4. **History-Aware Symptom Checker**
   - Uses user history + medications + allergies + prior episodes.
   - Risk triage: self-care, clinic visit, urgent, emergency.
   - Produces a pre-consult brief users can share with doctors.

5. **Voice Health Assistant**
   - Multilingual speech in/out (English + major Indian languages).
   - Can answer medication schedule, test prep, diet advice, and follow-up reminders.
   - Converts doctor audio notes to structured records.

6. **Elderly Caregiver Mode**
   - Family access with role-based permissions.
   - Medication adherence dashboard, SOS alerts, missed-check alerts.
   - Weekly caregiver digest + escalation rules.

7. **WhatsApp-first Upload Hub (priority channel)**
   - User sends reports/prescriptions/audio on WhatsApp.
   - Bot auto-classifies, OCRs, extracts entities, asks clarifying questions.
   - Ad slots in idle/utility moments (with strict healthcare compliance).
   - Parallel support: upload via app/web drag-drop/camera scan.

8. **Smart Band Integration (non-Google Play / pure health bands)**
   - BLE ingestion service + vendor SDK adapters.
   - Sync steps, HR, SpO2, sleep, HRV, stress, skin temp (if available).
   - Offline caching + delayed sync for low-connectivity users.

## 4) User journeys
1. **Onboarding**: mobile number/WhatsApp OTP → profile → languages → conditions → consent.
2. **Upload**: WhatsApp media or app scan → AI extraction → user validation → timeline update.
3. **Consult prep**: symptom checker + history summary → doctor-share PDF/WhatsApp summary.
4. **Post-visit**: prescription upload + medication reminders + adherence tracking.
5. **Continuous wellness**: wearable sync + seasonal alerts + weekly risk score.
6. **Elderly workflow**: caregiver gets alerts for misses/anomalies and can coordinate teleconsult.

## 5) System architecture plan

### Channels
- Web app (React/Next.js)
- Mobile app (Flutter/React Native)
- WhatsApp Business API bot
- Voice gateway (ASR/TTS service)

### Core backend services
- Identity & consent service
- Upload ingestion service (media, PDFs, audio)
- Clinical NLP pipeline (OCR, entity extraction, coding)
- Health Graph service (FHIR-inspired schema)
- Recommendation/alerts engine
- Notification service (WhatsApp/SMS/push/email)
- Ads policy engine (safe placement rules)

### Data & AI layer
- Document OCR + medical NER
- Summarization and timeline builder
- Risk scoring models
- Rules engine for red flags
- Explainability module (show why each alert exists)

## 6) Data model (high level)
- Patient profile
- Conditions/problem list
- Medications & adherence
- Allergies/intolerances
- Lab results & trends
- Encounters/consult notes
- Procedures/immunizations
- Vitals + wearable streams
- Symptoms episodes
- Care plans/goals
- Consent/audit trail

## 7) Trust, safety, and compliance guardrails
- Explicit informed consent for data use and sharing.
- Role-based access (patient, caregiver, clinician).
- Encryption at rest/in transit; key rotation.
- PII isolation and audit logs.
- Medical disclaimers: AI is assistive, not definitive diagnosis.
- Escalation for emergency symptoms.
- Ad-policy constraints: never interfere with urgent medical guidance.

## 8) Roadmap (phased)

### Phase 0 (4-6 weeks): Foundations
- Identity, consent, profile, storage, baseline schema.
- App/web upload and simple OCR pipeline.

### Phase 1 (8-12 weeks): MVP launch
- First-page Unified Timeline.
- WhatsApp upload bot.
- History-aware symptom checker (v1).
- Seasonal alerts (v1 rules).
- Caregiver mode (v1).

### Phase 2 (8-10 weeks): Intelligence expansion
- AI second opinion (with guideline grounding).
- Voice assistant multilingual.
- Wearable band integrations (top 3 vendors).

### Phase 3 (ongoing): Scale and ecosystem
- Provider portals, insurer integrations, population analytics.
- Research opt-in cohorts.
- Advanced personalization and preventive pathways.

## 9) Future unique features (post-MVP)
1. Digital twin wellness simulation (lifestyle scenario predictions).
2. Medication interaction radar with meal/timing optimization.
3. Family hereditary risk graph.
4. Auto-insight cards from long-term wearable patterns.
5. Preventive care calendar (vaccines/screenings by age/sex/risk).
6. Mental wellness mode (stress-burnout-sleep loops).
7. Chronic disease coach (diabetes, thyroid, BP).
8. Rural low-bandwidth mode with voice-only UX.
9. Pharmacy and diagnostics marketplace with quality scoring.
10. Consent-based anonymous research data donation.

## 10) Success metrics
- D30 retention
- % users uploading via WhatsApp vs app/web
- OCR extraction accuracy
- Time-to-structured-record
- Alert precision/recall
- Medication adherence improvement
- Elderly adverse-event reduction proxy
- User trust score and NPS

## 11) Execution plan for next step
1. Freeze requirements and legal constraints for WhatsApp + ads.
2. Design FHIR-like canonical schema and data contracts.
3. Build ingestion + extraction + validation loop.
4. Launch timeline UI and symptom checker v1.
5. Add seasonal alerts and caregiver mode.
6. Pilot with 50–100 users and iterate.
7. Then draft the full Antigravity build prompt with technical specs.

## 12) Phase execution files
Detailed execution files for each roadmap phase are available in `docs/phases/`:
- `phase-0-foundations.md`
- `phase-1-mvp-launch.md`
- `phase-2-intelligence-expansion.md`
- `phase-3-scale-ecosystem.md`
