# Clarity Log — Bhakti Tunes (working name)

_Updated 2027-01-01_
**Readiness:** Evaluation can start (provisional) · 4 questions block approval · 0 of 4 blocking questions answered

A question is **blocking** if a phase can't sensibly proceed without it and it has no default (facts, assumptions), or the owner must confirm its default before approval (decisions).

No interview happened (brief supplied, owner unavailable): defaults were taken and logged in DECISIONS.md as *unconfirmed*; they are listed first below.

## Readiness by phase

| Phase | Ready? | Blocked by |
|---|---|---|
| Evaluation (evaluate-idea) | provisional (done v1) | Q-01 confirms the lens |
| Design direction (design-direction) | provisional | Q-02 (language/market) |
| PRD draft (write-prd) | no | Q-02, Q-08 |
| Validation test (validate-idea) | yes | — (T1–T5 in EVALUATION §12) |
| Approval | no | Q-01, Q-02, Q-03, Q-05 |
| Naming (name-product) | provisional | Q-02 |
| Tech stack (tech-stack) | no | Q-08 |
| PRD full (write-prd) | no | Q-05, Q-09 |

## Open questions

| ID | Question | Why it matters | Blocks | Type | How to find out | Owner | Default if unanswered |
|---|---|---|---|---|---|---|---|
| Q-01 | Is the goal side income / a business (brief §Goal), or also a learning or portfolio project? | Sets the verdict lens | Approval | Decision | Ask owner | Owner | *Unconfirmed default taken:* business lens (stated "side income, possibly a business") |
| Q-02 | Which single language and market launch first? | Nine languages are unbuildable; the pivot needs one wedge | Design direction, PRD draft, Naming | Decision | Ask owner (family's mother tongue) + T1 | Owner | *Unconfirmed default taken:* US/UK diaspora, English + the owner's family language; India second |
| Q-03 | What access does the owner personally have to diaspora parents, temples/classes, creators? | Distribution is the weakest unknown | Approval | Fact | Owner lists 10 named contacts/groups | Owner | none — must be found out |
| Q-04 | Will the owner accept a reset success metric (300 paying families by month 6) instead of 5,000? | 5,000 is not reachable on ₹5,000/month | Approval | Decision | Ask owner after T1 | Owner | Recommended: 300 by month 6, 1,500 by month 18 |
| Q-05 | Will diaspora parents pay ~$39/yr (or $6.99/mo) for an ad-free devotional sing-along app? | Monetization and Differentiation capped until known | Approval, PRD full | Fact | T1 landing page + T2 interviews | Owner (Claude drafts page) | none — must be found out |
| Q-06 | How many Indian parents pay for any kids app, and at what annual price? | Sizes the India second market | PRD full | Fact | Desk research (Kutuki, ChuChu TV Pro, Kiddopia India pricing/installs) + T2 | Claude | none — must be found out |
| Q-07 | What do diaspora families pay per year for weekend culture classes (Bala Vihar etc.)? | Price anchor for the payer | Pricing | Fact | Open 3 registration pages (R11) | Claude | none — must be found out |
| Q-08 | Exact current text of Apple Guideline 1.3 (Kids), COPPA applicability to Family Voices recordings, UK Online Safety Act scope for private family audio, DPDP consent mechanism | Risk score; tech and consent design | Tech stack, PRD draft | Fact | developer.apple.com guidelines page; one-hour lawyer check | Owner (lawyer) / Claude (Apple page) | none — must be found out; until then design for the strictest reading |
| Q-09 | Which of the planned bhajans are public-domain compositions; what would one film song licence cost? | Content plan and legal risk | PRD full | Fact | Per-song authorship check; IPRS/publisher quote | Claude / Owner | none — default plan excludes film songs |
| Q-10 | Do Story Duniya, Gurukula, Indic Roots, Vedify, Caribu/Readeo-type apps already do parts of this (prices, installs, family-recording features)? | Differentiator test completeness | Design direction | Fact | Open the 6 store pages (R6), 2 searches | Claude | none — treat as unknown |
| Q-11 | Who records vocals per song, and can the family deliver 30 clean tracks in 6 weeks? | Content feasibility | Plan | Fact | Ask owner; record 3 test songs | Owner | none — must be found out |

## Assumptions the idea depends on (ranked by risk)

| ID | We believe… | If wrong, then… | Evidence so far | Test | Status |
|---|---|---|---|---|---|
| A-01 | Parents will pay for devotional content they can get free on YouTube | No business; portfolio project only | Diaspora pays for classes (R11); tiny apps have few installs (R4, R5) | T1, T2 | Untested |
| A-02 | Grandparents will record songs/stories into an app and children will replay them | Differentiator collapses to Parity | Brief's problem statement only | T4 | Untested |
| A-03 | 30–50 songs retain a 2–6-year-old beyond week 2 | Churn; needs more content than the budget allows | None | T5 | Untested |
| A-04 | Suno instrumentals + human vocals sound authentic enough to elders | No word of mouth; re-record with musicians | Suno rights OK on paid plans (R16); authenticity unknown | T3 | Untested |
| A-05 | The owner's family/friends can produce clean vocals in 1–2 languages within 6 weeks | Launch slips; content cost appears | None | Q-11 | Untested |
| A-06 | An ad-free, parent-paid model is required for kids apps in India/US/UK | (If wrong, a free tier is possible later) | R13, R14, R15 | Q-08 | Supported |
| A-07 | The 8-week launch target is achievable | Only for the content-only pivot | Scope maths (EVALUATION §10) | Build plan | Contradicted (as briefed) |

## Answered

| ID | Answer | Source (owner, research link, test) | Date | Changed |
|---|---|---|---|---|
| — | (none yet; brief facts used as stated) | PROJECT_BRIEF v1 | 2027-01-01 | — |
