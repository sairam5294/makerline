# AUDIT — SlotEase · 1 Jan 2027 · tier: team · depth: Standard (desk audit)

Read-only desk audit of the material in INTAKE.md (E-xx). No live product, staging, repo, design file or analytics tool was reachable, so no journey was walked; see "Not tested". Agents were not available as subagents; the ux-reviewer, accessibility-auditor, privacy-reviewer and data-analyst roles were played inline. The kit's `product-standards` files referenced by the skill were not in the kit provided; WCAG 2.2 AA was applied directly.

## Summary

| Lens | Health | Basis |
|---|---|---|
| Usability (clinic onboarding and schedule setup) | at risk | 68% quit onboarding; 46% of tickets are "how do I add a schedule"; "two days" setup (E-03, E-02, E-05) |
| Usability (patient booking) | needs work | "patients still call to book" (E-06); competitors claim 30-second booking (E-07, unverified) |
| Accessibility | at risk | keyboard failure on the date picker, reported by QA (E-09) — a Level A failure on the main patient journey |
| Performance | not tested | — |
| Content | not tested | — |
| Trust and privacy | unknown | health-related bookings under DPDP Act 2023; not tested |
| Funnel | at risk | 0.74% of sign-up starts pay; the larger leak is after onboarding (2.3% of finished) |
| Operations | needs work | ≈ 137 tickets/month for 14 paying clinics; 75% fall in three fixable themes |
| Delivery health | unknown | no deploy or incident data |

The three findings that matter most: **AU-03** (onboarded clinics don't convert), **AU-02/AU-01** (schedule setup and 9-step onboarding drive both drop-off and support load), **AU-06** (keyboard-inaccessible booking). Cheapest high-impact fix: AU-06 (days) and moving the GST upload out of the trial path (AU-01, ≈ 1 engineer-week, pending A-04).

Core journeys inferred (none walked): J1 clinic sign-up → onboarding → first booking received; J2 therapist schedule setup; J3 patient books → gets reminder → attends.

## Findings

| ID | Journey / screen | Finding | Evidence | Severity | Business impact (estimate, maths shown) | Fix | Effort |
|---|---|---|---|---|---|---|---|
| AU-01 | J1 onboarding (9 steps, GST upload) | 9 steps before value; a document upload sits inside the trial path | E-03, E-04 | Major | 1,290 of 1,900 starts quit before finishing (68%). If completion rose from 32% to 45% (assumption: 9 → ≤ 5 steps, GST deferred to first invoice), 633 starts/month × 13 pp ≈ +82 onboarded/month; at today's 2.3% pay rate ≈ +1.9 paying/month. Real value comes only with AU-03. | Cut to ≤ 5 steps; GST certificate requested before first invoice, not before trial (pending A-04); show progress and save partial state | S (1 eng-week + 2 designer-days) |
| AU-02 | J2 schedule setup | Adding a therapist's schedule is the single biggest "how do I" and takes a receptionist days | E-02 (46% ≈ 190 tickets/90 d), E-05 | Major | Support time: 190 × 20 min (A-07) ÷ 60 ≈ 63 h/90 d ≈ 21 h/month. A guided wizard or spreadsheet/CSV import is assumed to remove half of these tickets (assumption, not the 46% share): ≈ 95 tickets/90 d ≈ 32/month ≈ 10.5 h/month freed, and setup from days to under an hour. | Schedule wizard with weekly template ("same hours Mon–Sat"), copy from another therapist, CSV import; inline help on the screen | M (2 eng × 3 weeks + 1 designer-week) |
| AU-03 | J1 onboarded → paying | 596 of 610 clinics that finished onboarding did not pay (97.7%) | E-03, E-06 (reported cause) | Major | This is the lever for the goal. Each +1 pp in onboarded-to-paying at today's volume = 633 × 0.321 × 0.01 ≈ 2.0 paying/month ≈ 12 by 30 June. To add 46 by June at today's starts, the rate must reach 46 ÷ (3,800 × 0.321) ≈ 3.8% (from 2.3%). Cause unproven: patient adoption (E-06) is the leading hypothesis; price is the alternative (Q-04). | First: 10 calls to onboarded-not-paying clinics (Q-10). Then: "first booking in 24 h" activation (share link + QR poster + WhatsApp message template to existing patients), and AU-04 | S for calls; M for activation kit |
| AU-04 | J3 SMS reminder | Patients don't receive reminders | E-02 (18% ≈ 74 tickets/90 d) | Major | 74 tickets/90 d ≈ 25/month ≈ 8 h/month at 20 min each (A-07). A missed reminder is a no-show the clinic blames on SlotEase, so it also feeds AU-03 (no number available). | Pull delivery reports; check sender/template registration and provider fallback (A-05); show delivery status per reminder in the clinic view so staff can see it without a ticket | S to investigate (1 eng-week); M if a second provider is needed |
| AU-05 | J3 patient booking | No WhatsApp booking; competitors advertise 30-second booking | E-07 (unverified), E-06 | Major | Cannot be quantified from the material. Parity gap that sales will meet in Pune and Hyderabad; effect on AU-03 is a hypothesis to test with the 10 calls before building. | WhatsApp booking via the Business API (template approval needed); only after Phase 1 checkpoint | L (2 eng × 6 weeks + 2 designer-weeks) |
| AU-06 | J3 booking page date picker | Cannot be operated by keyboard | E-09 (QA, not reproduced by us) | Blocker | Keyboard-only and many screen-reader users cannot book at all; fails WCAG 2.2 SC 2.1.1 Keyboard (Level A), likely 2.4.7 Focus Visible and 4.1.2 Name, Role, Value. Launch market: India's RPwD Act 2016 expects accessible ICT services; treat as a must-fix before expansion. | Use a native `<input type="date">` or an accessible date-picker pattern (arrow keys, Escape, focus return, labelled grid); add a typed-date fallback; re-test with keyboard and one screen reader | S (≤ 3 eng-days) |
| AU-07 | Billing | Billing generates 1 in 9 tickets | E-02 (11% ≈ 45 tickets/90 d) | Minor | 45 × 20 min ÷ 60 ≈ 15 h/90 d ≈ 5 h/month; also Finance's time (unknown). | Self-serve invoice and GST-detail download; plain-words billing page | M |
| AU-08 | Operations: support scaling | Ticket volume grows with every clinic the goal adds | E-01, E-02, E-11 | Major | Today ≈ 137 tickets/month. Upper bound (all tickets from paying clinics): 9.8/clinic/month × 60 = 588/month (4.3×). Lower bound (tickets follow new sign-ups): reaching 60 needs 1.64× starts → ≈ 225/month. Either way the goal "without hiring more support" fails unless tickets per clinic fall by at least a third. | AU-02, AU-04, AU-07 together plus a help centre for the top 10 questions | see rows |
| AU-09 | Trust and privacy | Patient booking data is health-related personal data; consent and retention not seen | launch market: DPDP Act 2023 | Unknown | Not tested; a gap here becomes a sales blocker with larger clinic chains. | Review consent text, retention and access controls before expansion | S to review |

Severity key: Blocker = users can't complete the journey or a legal accessibility failure; Major; Minor.

## Data-analyst note (funnel maths)

- Baseline to 30 June (assumption A-06): 633 starts/month × 6 = 3,800 starts × 0.74% ≈ 28 new paying → **≈ 42 clinics** with no change.
- "Sales problem" check (E-08): hitting 60 on sales alone needs ≈ 1,040 starts/month (1.64×) — and proportionally more onboarding tickets (AU-08). The arithmetic works; the support constraint does not.
- Activation case: if AU-01/02/04/06 ship by end of February and completion reaches 45% and pay rate 3.5% (both assumptions) for March–June: 2,532 × 0.45 × 0.035 ≈ 40, plus January–February at today's rates 1,266 × 0.321 × 0.023 ≈ 9 → ≈ 49 new → **≈ 63**. Mid case (40%, 3.0%): ≈ 30 + 9 → **≈ 53**. The goal is reachable only if both rates move; the plan must measure them at a checkpoint.

## What works (keep and protect)

- Top-of-funnel demand is real: 1,900 clinic sign-up starts in 90 days without paid acquisition data suggesting otherwise (E-03).
- 14 clinics pay and stay; 610 clinics completed a 9-step onboarding, so the value promise lands (E-03).
- Support themes are concentrated (75% in three themes), which makes them fixable (E-02).

## Client operations (from what we can see)

| Team | How it works now | Fix (AI or not) | Hours freed / month (estimate) | Data | Who approves | Effort | Already planned? |
|---|---|---|---|---|---|---|---|
| Support | ≈ 137 tickets/month; 46% schedule how-to, 18% SMS, 11% billing (E-02) | Schedule wizard + help centre (plain fix first); later, suggested replies for the top 10 questions | ≈ 10.5 (AU-02) + ≈ 4 (SMS status in-app, half of 8) + ≈ 2.5 (billing self-serve, half of 5) ≈ 17 h/month, all at 20 min/ticket (A-07) | ticket export tagged by account status | Head of Product; CTO for in-app status | S–M | unknown |
| Onboarding | Self-serve, 9 steps, GST upload; "two days" of receptionist time per clinic (E-04, E-05) | Step cut + concierge setup from a one-page form for clinics that ask | clinic-side: ≈ 14 h per clinic (2 days, E-05) → under 1 h | per-step drop-off (Q-09) | Head of Product; Finance for GST timing | S | unknown |
| Sales | Notes show two objections: setup effort and patients calling (E-05, E-06) | Activation kit (QR poster, patient message template) sales can hand over on day one | not estimable | call outcomes (Q-04) | Head of Product | S | unknown |
| Billing | 11% of tickets (E-02) | Self-serve invoices with GST detail | ≈ 2.5 h/month support + Finance time (unknown) | invoice process (ask Finance) | Finance lead | M | unknown |

In anything the client reads, call this "time your team could get back".

## Quick wins (S, Major+) vs projects

- Quick wins: AU-06 keyboard date picker (≤ 3 days) · AU-01 defer GST upload and cut steps (≈ 1 week, pending A-04) · AU-04 SMS delivery investigation (1 week) · AU-03 ten clinic calls (no build).
- Projects: AU-02 schedule wizard/import (M) · AU-03 activation kit (M) · AU-05 WhatsApp booking (L) · AU-07 billing self-serve (M).

## Not tested (say so, never "compliant")

No failures found beyond AU-06 because nothing else could be tested: no usability walk of any journey; no automated accessibility scan, contrast, zoom or screen-reader check; no performance or Core Web Vitals; no microcopy review; no consent, permission or privacy-policy review; no per-step funnel; no deploy or incident data; no competitor journeys opened (E-07 is a relayed claim). AU-06 is QA's finding and was not reproduced by us. The Standard audit should be re-run on staging before anything is called fixed.

## Feeds

AU-01…AU-09 → options in the decision memo (exec/); IDEAS.md rows (Source "Audit") if a backlog is kept.

Sources: INTAKE.md E-01…E-11, A-01…A-07; ENGAGEMENT.md.
