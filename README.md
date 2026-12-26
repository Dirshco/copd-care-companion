# COPD Care Companion

Public web tester version for users and physician reviewers. **Version 1.1.3 — updated Dec 26, 2026. Clinical review pending.**

**Live app:** https://dirshco.github.io/copd-care-companion/

## What it includes
- Mobile app layout with bottom tabs (Home, Meds, Breathe, Log, More), 13-step skippable/progressive onboarding with quick start
- Governance pack in-app: content owner (CRF/TGRF), version, update/next-review dates, citations (GOLD, NHLBI, CDC, Smokefree.gov, 988), feedback route, changelog
- Clinician-authored action plan with provenance (source, author/clinic, plan and review dates), word+symbol zones (not color alone), red-flag screen
- Daily assessment with mMRC descriptors, optional peak-flow log with outlier check, progressive 7/14/30-day trends
- Trend Coach guardrails: rule-based only (not AI/diagnosis/treatment), missing-day and severity-jump flags, discuss-with-clinician wording
- Medication list with neutral wording (app never sets doses — exact label directions entered by user), clinician-entered rescue maximum with no redosing advice
- CAT (8 areas, 0–40) + mMRC history, exacerbation history (past-12-month count), PHQ-2/GAD-2 screens (not diagnoses) with 988/911 resources
- Smoking-cessation plan + quitline/Smokefree.gov, pulmonary rehab referral status + activity log, goals + weekly summary
- Inhaler technique videos + teach-back checklist, vaccination record with CDC schedule prompts (eligibility confirmed by clinician/pharmacist)
- Animated breathing face: pursed-lip, box 4-4-4-4, 4-7-8, diaphragmatic
- Accessibility: 48px targets, visible focus, text-size settings, high contrast, reduced-motion support; top disclaimer banner dismissible via ✕ (remembered on-device; full text in More → Terms & disclaimer; emergency/red-flag warnings stay visible)
- Consent notice, scoped caregiver share text, export report, backup/restore with validation, delete-all
- Reminders: browser notifications (limits stated) plus downloadable calendar (.ics) reminders for check-ins and morning/evening medicines
- Emergency card, AirNow link, unranked pulmonologist search links, share-app link (shares only the URL), physician-validation form

## Privacy & limitations of this static version
- Entries are stored only in the browser (`localStorage`, unencrypted) on the user's device; nothing is uploaded by the app. Not a medical record; anyone with the unlocked device/browser profile may read entries.
- No AI diagnosis/treatment, no automatic dose or oxygen changes, no clinician dashboard/EHR, no native push notifications in this static GitHub Pages version.
- Educational self-management support only. Not a medical device; does not provide medical advice, diagnosis, or treatment. Follow your clinician-authored plan; call 911 for severe symptoms, 988 (U.S.) for mental-health crisis.
- Clinical review pending. Store publication still needs a native wrapper, privacy labels, legal/clinician review, screenshots, and support/privacy URLs.

Lead: Nadir Abdelrahman, MD, CMD — Combined Research Foundation (CRF) / Telegeriatric Research Fellowship (TGRF).
