# SlotEase — brief for the Head of Product · 1 Jan 2027

**Recommendation:** Fix activation before pushing sales: in January–February cut onboarding to five steps, make schedule setup a ten-minute job, fix SMS reminders and the keyboard-blocked date picker; open Pune and Hyderabad once completion and tickets per clinic have moved. **Decision needed:** approve this sequence for the 2 engineers + 1 designer, and confirm the goal, by 8 January.

**Your goal:** "Get to 60 clinics by June without hiring more support" (your Slack message; please confirm). · **Where it stands today:** 14 clinics pay; 68 in 100 quit onboarding; 2 in 100 finishers pay; about 137 tickets a month. At today's rates: about 42 clinics by 30 June, not 60.

## What we found (3 points, each with evidence)

| Finding | Evidence | Why it matters |
|---|---|---|
| Clinics finish onboarding and don't pay: 596 of 610 in 90 days | Funnel export (AU-03); quote "patients still call to book" | The lever: +1 point in onboarded-to-paying ≈ 2 clinics a month (633 starts × 32% × 1%). Sales alone needs 1.64× the sign-ups. |
| Setup is the main cost: 46% of 412 tickets are "how do I add a therapist's schedule"; onboarding is 9 steps with a GST upload | Support export; quote "setup took my receptionist two days" (AU-01, AU-02) | At 60 clinics today's pattern needs 1.6–4.3× the support people (AU-08); the goal fails on its own constraint unless tickets per clinic fall. |
| Patients cannot book by keyboard | QA test of the date picker (AU-06) | Keyboard and screen-reader users cannot book (WCAG Level A). Days to fix; a must before new cities. |

## Options

| Option | What it takes | Expected effect (estimate) | Advantage | Risk |
|---|---|---|---|---|
| Recommended: activation first, then WhatsApp | Jan–Feb: 4 fixes (about 10 engineer-weeks); Mar–May: WhatsApp booking (12) if the checkpoint passes | Mid case ≈ 53 clinics by 30 June (completion 40%, paying 3% from March); ≈ 63 only if 45% and 3.5% (assumptions, to confirm) | parity | Both rates must move; read-outs end of January and February. Cost: new cities open in March |
| Alternative: sales push now | Open two cities, double sign-ups | ≈ 61 if sign-ups double from March; tickets about double (275/month), breaking "without hiring more support" | — | Keyboard-blocked booking reaches new cities |
| Non-build: concierge setup | Support sets up schedules from a one-page form, 40 clinics a month | Tests the activation bet in 4 weeks for ≈ 80 support-hours a month; +4 clinics (assumption) | — | Doesn't scale; the Phase 1 test, not the plan |
| Do nothing | — | ≈ 42 clinics; accessibility exposure stays | — | Goal missed by 18 |

## Next 30 days

| Step | Owner | Done when |
|---|---|---|
| Confirm goal and sequence | Head of Product | Written yes by 8 January |
| Keyboard-accessible date picker | Engineering | Keyboard and screen-reader re-test passes |
| 10 calls to onboarded-not-paying clinics | Designer + Sales | Reasons tallied: patients vs price vs feature |
| GST upload moved to "before first invoice"; five steps | Engineering + Designer; Finance lead agrees | Completion measured for one week |
| SMS delivery report reviewed | CTO | Root cause named, fix sized |

<!-- internal -->
Effort by person: engineer A date picker then onboarding; engineer B SMS then schedule wizard; designer calls and wizard. If the wizard slips past February, extra build help at the agency day rate of ₹18,000 for 15 days ≈ ₹2.7 lakh; not offered yet. The Head of Product's "it's a sales problem" stance is the main pushback; lead with the support-load maths.
<!-- /internal -->

Sources: AUDIT.md AU-01…AU-09; INTAKE.md E-02, E-03, E-05, E-06, E-09, A-01…A-07.
