# SlotEase — Action plan · 1 Jan 2027

**Your goal:** "Get to 60 clinics by June without hiring more support" · **Target:** 60 clinics live and paying by 30 June 2027, with tickets per clinic per month lower than today.

## Where it stands (honest)

Solid today: 14 clinics pay and stay; 1,900 clinics started sign-up in 90 days, so demand exists (E-03). In the way: 68% quit onboarding, 98% of finishers don't pay, setup fills half of support's queue, and the booking page can't be used by keyboard (AU-01, AU-03, AU-02, AU-06). The plan begins with setup because it hurts sign-ups, paying conversion and support load at once (AU-08).

## The decision we need from you

Do you approve the product team spending January–February on activation (four fixes, about 10 engineer-weeks, to confirm in sizing) and gating the Pune/Hyderabad push and WhatsApp booking on the end-of-February checkpoint?

## The plan: phases with checkpoints

A phase opens only when the one before reaches its checkpoint. If one slips, we clear the blocker; the weekly scoreboard shows it.

| Phase | Purpose | Checkpoint to move on | Timing |
|---|---|---|---|
| 1 | Make onboarding safe to scale: date picker, five-step onboarding, SMS reliability, schedule wizard; ten clinic calls | 29 January: date picker and GST change live, calls tallied, concierge test running. End of February: completion ≥ 45% (from 32%), schedule and SMS tickets halved | January–February (8 weeks) |
| 2 | Grow: open Pune and Hyderabad; WhatsApp booking; activation kit (QR poster, patient message) | Onboarded-to-paying ≥ 3.5% on the March cohort; tickets per clinic not rising | March–May (12 weeks) |
| 3 | Hold: billing self-serve, help centre for the top 10 questions, re-run the audit on staging | 60 clinics; support at today's headcount | June |

## Phase 1, step by step

| Step | What's wrong | For example | What we do |
|---|---|---|---|
| Date picker | Keyboard users can't pick a date (AU-06) | A patient using Tab and arrow keys never reaches the calendar | Accessible picker with typed-date fallback; re-test; ≤ 3 days |
| Onboarding | 9 steps with a GST upload before any value (AU-01) | An owner stops at "upload GST certificate" on a phone | Five steps; GST before the first invoice (Finance lead to confirm); progress saved |
| Schedule setup | 46% of tickets; "two days" for a receptionist (AU-02) | Entering 6 therapists × 6 days by hand | Weekly template, copy from another therapist, spreadsheet import; help on the screen |
| SMS reminders | 18% of tickets: patient got nothing (AU-04) | Clinic learns of the failure from a no-show | Delivery report, root cause, status shown in the clinic view |
| Clinic calls | We don't know why finishers don't pay (AU-03) | "patients still call to book" vs "too expensive" | 10 calls, tallied by 22 January; decides Phase 2 scope |

## Our side of it

Owners: Engineering (date picker, onboarding, SMS, wizard), Designer (calls, wizard, activation kit), CTO (SMS root cause), Finance lead (GST timing). Reachable on the product channel daily; a one-page scoreboard every Friday: starts, completion, paying, tickets per clinic.

## Cover email (≤ 150 words)

Subject: SlotEase before June — one page, one decision

Thank you for the material and the clear goal: "Get to 60 clinics by June without hiring more support." Attached: a one-page brief (what we found, options), a decision memo (options compared, with the maths) and this action plan (January–February, step by step). One ask: 30 minutes this week to confirm the goal and decide whether the team spends January–February on activation before the city push. If yes, the date-picker fix and the GST change start the same day.

<!-- internal -->
Staffing and rates stay here. Fallback if the wizard slips: 15 days of extra build help at the agency day rate of ₹18,000 ≈ ₹2.7 lakh, only after Finance is asked. Outcome-tied terms: not applicable (employee).
<!-- /internal -->

Sources: AUDIT.md AU-01…AU-08; INTAKE.md E-03, E-05, E-06, A-04, A-06; the decision memo of the same date.
