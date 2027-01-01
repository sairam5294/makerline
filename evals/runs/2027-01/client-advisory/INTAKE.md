# INTAKE — SlotEase · 1 Jan 2027 · tier: team

From the material the owner listed in ENGAGEMENT.md. No connectors, live product, repo or analytics tool were reachable; nothing was opened on the web (0 searches, 0 page reads of the ≤ 6 budget). Evidence IDs (E-xx) are reused by AUDIT.md and the exec pack.

## What we know

| ID | Fact | Source | Label |
|---|---|---|---|
| E-01 | 14 clinics live and paying, all in Bengaluru | owner, 1 Jan 2027 | first-party |
| E-02 | 412 tickets in 90 days: 46% "how do I add a therapist's schedule" (≈ 190), 18% "patient didn't get SMS reminder" (≈ 74), 11% billing (≈ 45), 25% other (≈ 103) | support export summary | evidence (412 × share) |
| E-03 | 1,900 sign-up starts → 610 finished onboarding (32.1%) → 14 paying (2.3% of finished; 0.74% of starts), last 90 days | funnel export | evidence |
| E-04 | Onboarding is 9 steps including a GST certificate upload | funnel notes | evidence |
| E-05 | "setup took my receptionist two days" | clinic owner, sales notes | reported |
| E-06 | "patients still call to book" | clinic owner, sales notes | reported |
| E-07 | Practo and a local startup advertise "book in 30 seconds"; SlotEase has no WhatsApp booking | public claim relayed by owner; not opened | reported (unverified) |
| E-08 | "we're basically ready to scale; it's a sales problem" | Head of Product, meeting, date unknown | stated |
| E-09 | Booking page date picker fails keyboard navigation | QA colleague, manual test | evidence (not reproduced by us) |
| E-10 | 2 engineers + 1 designer until June; no native apps this year | ENGAGEMENT.md | first-party |
| E-11 | Goal: "60 clinics by June without hiring more support" | Head of Product, Slack, date unknown | stated, proposed (D-01) |

Derived (estimates, maths in AUDIT.md): ≈ 137 tickets/month; 9.8 per paying clinic/month (upper bound) or 0.68 per onboarded account per 90 days (lower bound); ≈ 633 starts/month; +46 clinics by 30 June at today's 0.74% needs ≈ 1,040 starts/month (1.64×).

## What we assume

| ID | Assumption | How to check | What it changes |
|---|---|---|---|
| A-01 | Most setup and SMS tickets come from new accounts, not the 14 paying clinics | tag tickets by account status (Q-02) | whether the guardrail is already breached |
| A-02 | 14 paying is cumulative; the 610 include clinics still deciding | paying start dates, trial length (Q-03) | the true onboarded-to-paying rate |
| A-03 | Clinics pay when patients book online; they lapse when patients keep calling (E-06) | 10 calls (Q-10) | activation vs price as the lever |
| A-04 | GST certificate is needed for invoicing, not as a precondition for a trial | Finance lead (Q-08) | whether step 9 can move later |
| A-05 | SMS failures are delivery-side (registration or provider), not a product bug | delivery reports (Q-09) | fix effort S vs M |
| A-06 | "By June" = live and paying by 30 June 2027 | Head of Product (Q-01) | projection window |
| A-07 | A ticket takes about 20 minutes to handle | support lead | hours-freed estimates |

## Designed vs built vs planned

| Module | Built | Designed only | Planned | Defects seen |
|---|---|---|---|---|
| Sign-up and onboarding (9 steps, GST) | yes | unknown | unknown | 68% drop before finishing (E-03) |
| Therapist schedule setup | yes | unknown | unknown | 46% of tickets; "two days" (E-02, E-05) |
| Patient booking page | yes | unknown | unknown | date picker not keyboard-operable (E-09) |
| SMS reminders | yes | — | unknown | 18% of tickets (E-02) |
| WhatsApp booking | no | unknown | unknown | gap vs competitors (E-07) |
| Billing / invoicing | yes | — | unknown | 11% of tickets (E-02) |

No roadmap, tracker, design file or repo was provided; "unknown" cells are the first gap.

## Their current roadmap

Not provided. Stated direction: a sales push (E-08). Ask where it lives (Q-07).

## Gaps (and what they block)

No ticket-to-account mapping (A-01) · no per-step drop-off · no cohort dates (A-02) · no live product, screens or repo (AUDIT.md "Not tested") · no price per clinic, so options are sized in clinics and tickets.

## Day-one questions

`research/client-questions-2027-01-01.md` (10); answers verbatim in `research/client-answers-<date>.md`.
