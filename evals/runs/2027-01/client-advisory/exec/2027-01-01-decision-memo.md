# Decision: what the product team does before June · 1 Jan 2027 · for the Head of Product

**Recommendation:** Option A, activation first — confidence **medium**, because 596 of the 610 clinics that finished onboarding in 90 days never paid, and 75% of 412 tickets fall in three fixable themes (AUDIT AU-02, AU-03).
**What would change our mind:** if the ten clinic calls say "price" rather than "patients still call to book", or if ticket tagging shows tickets come mainly from paying clinics' daily use rather than setup, we switch to a pricing and packaging option and keep only the accessibility and SMS fixes.

## Context (≤ 5 lines)

Your goal: "Get to 60 clinics by June without hiring more support" (Slack; please confirm). Constraint: 2 engineers + 1 designer until June, no native apps. Today: 14 paying clinics, about 137 tickets a month. At today's rates we reach about 42 clinics by 30 June (633 starts/month × 6 × 0.74%). Needed now because the city push and the product work compete for the same five months.

## Options compared

| | A: Activation first, then WhatsApp | B: Sales push now, product as is | C: Concierge setup (no build) | Do nothing |
|---|---|---|---|---|
| What it is | Jan–Feb: five-step onboarding (GST after trial), schedule wizard/import, SMS reliability, keyboard date picker. Mar–May: WhatsApp booking if the February checkpoint passes. Bengaluru sales continue; new cities after the checkpoint | Open two cities, aim to double sign-up starts; product unchanged | Support sets up schedules from a one-page form within 24 h (cap 40 clinics/month); sales hands over a QR poster and patient message | — |
| Effect on clinics live and paying (estimate, maths shown) | Jan–Feb at today's rates: 1,266 × 32.1% × 2.3% ≈ 9. Mar–Jun mid case (completion 40%, paying 3.0%, assumptions): 2,532 × 0.40 × 0.030 ≈ 30 → **≈ 53**. Upside only if 45% and 3.5%: ≈ 40 → **≈ 63** | If starts double from March: 9 + 2,532 × 2 × 0.74% ≈ 47 → **≈ 61** | 40 × 4 months = 160; at 5% paying (assumption) ≈ 8 vs 3.7 baseline → **+4**, plus the answer to the activation question | **≈ 42** |
| Effect on tickets per clinic (guardrail) | Down: about 95 schedule and 37 SMS tickets fewer per 90 days (assumption: half of each theme removed) ≈ 44 fewer a month of 137 | Up: tickets scale with sign-ups → about 275/month from March; support must roughly double | Flat; adds about 80 support-hours a month (40 × 2 h) | Flat; at 60 clinics 225–588 tickets/month |
| Cost / effort | About 10 engineer-weeks + 3 designer-weeks in Phase 1; 12 + 2 for WhatsApp; fits 2 engineers × 20 weeks with a 20% buffer. New cities open about 8 weeks later | Sales and marketing time; none from the team | Support time; form and poster (designer, 2 days) | — |
| Time to first result | Date picker in days; onboarding change in 2 weeks; cohort read end of February | Sign-ups from March; paying clinics from April | 4 weeks | — |
| Main risk | Both rates must move; if only completion moves we gain about 10 clinics | Breaks the "without hiring" constraint; keyboard-blocked booking reaches new cities | Doesn't scale; a test, not a plan | Goal missed by about 18 |
| Reversible? | Yes; each fix stands alone | Partly; reputation in new cities is not | Yes | — |
| Advantage | parity (competitors claim 30-second booking; WhatsApp is table stakes) | — | — | — |
| Evidence | AU-01, AU-02, AU-03, AU-04, AU-06, AU-08 | E-08, AU-08 | AU-02, AU-03, E-05 | E-03 |

Honest note: projections rest on assumptions A-01…A-07 (INTAKE.md); the competitor claim is relayed, not checked; the keyboard failure is QA's, not reproduced by us. No option guarantees 60; only A makes more sign-ups affordable under your constraint.

## If you choose A

| Step | Owner | Checkpoint ("we move on when…") |
|---|---|---|
| 1. Fix the date picker; move the GST upload to "before first invoice" (Finance lead's yes); cut onboarding to five steps | Engineering + Designer; Finance lead | Keyboard re-test passes; completion in the first two weeks of February ≥ 40% (from 32%) |
| 2. Ten calls to onboarded-not-paying clinics; SMS root cause; schedule wizard/import | Designer + Sales; CTO; Engineering | Interim read-out 29 January: date picker and GST change live, calls tallied, concierge test running. February: schedule how-to tickets ≤ 45 (from about 63 a month); SMS tickets halved |
| 3. Checkpoint review, end of February | Head of Product | Completion ≥ 45% and onboarded-to-paying trending ≥ 3% → open Pune/Hyderabad and start WhatsApp; otherwise pivot as above |

Weekly: a one-page scoreboard — starts, completion, paying, tickets per clinic.

<!-- internal -->
Commercial view: A costs nothing beyond the team's time; B needs a support hire Finance has ruled out. If the wizard slips, extra build help at the agency day rate of ₹18,000 (15 days ≈ ₹2.7 lakh) is the fallback, internal until Finance is asked. Keep engineer B off sales-tooling asks until the checkpoint. The Head of Product may read A as "blaming the product"; frame it as making the sales push affordable.
<!-- /internal -->

Sources: AUDIT.md AU-01…AU-09, data-analyst note; INTAKE.md E-01…E-11, A-01…A-07; DECISIONS.md D-01…D-03.
