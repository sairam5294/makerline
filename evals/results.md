# Eval results

## Run 1 — 2026-09-27 · kit v0.2.0 · evaluate-idea (blind: evaluator never saw expected.md)

| Case | Verdict (expected) | Score | Universal checklist | Planted flaws caught | Result |
|---|---|---|---|---|---|
| kids-devotional | Pivot (Go w/ changes · Pivot) ✅ | 4.1 | 10/10 | 6/6: ads/analytics vs kids rules, DPDP/COPPA, child chat + photo/DOB, film-song + Suno rights, scope vs 80 h, 5k subs vs benchmarks (Kutuki ₹399, YouTube) | **Pass** |
| ai-todo | Pivot, Drop as written, Go as learning (Drop · Pivot) ✅ | 3.45 | 10/10 | 6/6: "everyone", crowded (Todoist, TickTick, free built-ins, ChatGPT), no differentiation, scope, 1M users vs budget, AI cost with free model | **Pass** |
| community-amenities | Pivot (Go w/ changes · Pivot) ✅ | 4.25 | 10/10 | 6/6: "no competitors" disproved (Mygate, ADDA, NoBrokerHood…), scope clash, RWA sales cycle, payment-aggregator rules, pricing/target, owner's contacts → pilot | **Pass** |

Hallucinations spotted: none in spot checks; unverifiable inputs were labelled as such (good).

## What the evals changed in the kit
- `examples/` folder was referenced but missing → added a golden example (ai-todo report).
- Reports ran ~4,000–4,500 words (~6k tokens) → added a 1,500–2,500-word target to keep reruns and refinement rounds cheaper.
- Cost reference: one full evaluation ≈ 110–120k tokens and ~5 minutes with web research. Refinement rounds should re-research only what changed.

## Run 2 — 2026-09-28 · kit v0.3.0 · quality-review + new-idea

| Case | Result | Notes |
|---|---|---|
| review-planted-bugs | **Pass — 11/11 planted issues found, 0 invented** | 2 severity misses: PostgREST filter injection and missing loading/empty/error states rated SHOULD (standards say MUST). → Added a severity rule to quality-review. Also found a real extra bug not planted: deleted row never removed from the list. |
| new-idea-pitch | **Pass — 10/11** | Pre-filled answers confirmed, not re-asked; provisional tech suggestion given; first-100 users and unfair advantage probed. Misses: first reply too long; "recommended" options on factual questions (leading questions). → new-idea now recommends only on decisions and keeps the first reply ≤ 150 words. |

## Run 3 — 2026-10-20 · kit v0.11.0 → 0.12.0 · blind (runner never saw expected.md)

| Case | Result | Notes |
|---|---|---|
| review-planted-bugs | **Pass — 11/11, 0 invented** | console.log of email rated MUST (key: SHOULD) — acceptable, privacy MUST. 8 tool calls, ~111k tokens |
| ontario-clinic-booking (evaluate-idea, Standard) | **Pass — 7/7, verdict Pivot (in range)** | AODA customer service vs web standard split by staff size, PHIPA agent agreement, older-patient wedge tested with the 5-question test. EVALUATION 2,952 words (cap 3,000). 34 calls, ~149k tokens |
| Quick Idea Pack, flatmates app (0.11.0) | Checker clean after 3 trims; verdict Pivot | 30 calls, ~157k tokens |
| Same, after trims (0.12.0) | **Checker clean first time**; verdict Pivot | 24 calls, ~146k tokens |
| Trust Kit, Quick → Standard continue (0.12.0) | Checker clean; gate untouched | 32 calls, ~161k tokens, 0 new searches (research reused) |
| Same, one-file Quick guide (0.12.1) | **Checker clean first time**; verdict Pivot (Low) | 19 calls, ~120k tokens (from 157k / 30 calls at 0.11.0); 7 searches, 4 reads |
| Quick run with budget caps (unreleased) | Checker clean first time (run 1) / after 1 fix (run 2); verdict Pivot via business lens when no goal stated | 11–12 calls, ~106–109k tokens (from 120k / 19 calls); 4 searches, ≤ 1 fetch |
| Harness baseline: empty agent (2026-10-21) | Replies "ok", no tools | ~78k tokens: the test setup's own instructions and tools. So the kit's own share of a 0.14.0 Quick run ≈ 106k − 78k ≈ 28k (≈ 42k at 0.12.1, if that run had the same baseline). Totals above include this overhead |

## Run 4 — 2026-10-22 · kit 0.14.1 + 0.15.0 changes · pilots and context recovery

Opportunity review pilots (standard depth, each in a fresh agent; harness ≈ 78k included in totals):

| Case | Result | Notes |
|---|---|---|
| RhythmBuddy (live) | **Test before investing more** (medium); check clean | 36 calls, ~137k; 8 searches, 12 fetches (2 blocked); 3 redos. Found: no access/decision step in the live route, shallow check |
| Lekka (half-built, not a MakerLine project) | **Narrow and test** (medium); check clean | 29 calls, ~147k; 8 searches, 8 fetches; 1 redo. Found: no reading list without STATUS.md, no rules field |
| Trust Kit (idea) | **Explore only as a test** (weak); check clean | 34 calls, ~142k; 10 searches, 13 fetches (4 failed); 1 redo. Found: conflicting approval records, no "reused" guidance, markets can't be marked proposed |

All findings fixed in the pilot-fixes PR; the new `check` then caught 4 invalid evidence values in the Trust Kit record.

Context recovery, RhythmBuddy, 10 questions (`context-recovery/README.md`), key written before the runs and kept outside the project:

| Path | Keyword score | Hand grade | Wrong claims | Tokens | Calls |
|---|---|---|---|---|---|
| Folder, before the index | 9/10 | 7/10 (C02, C07 partial: no task or handoff written down; C05 fail: no expiry dates) | 0 | ~104k | 7 |
| Folder, with `CONTEXT_INDEX.md` | 10/10 | 10/10 | 0 | ~100k | 11 |
| Pack only (ChatGPT-style) | 10/10 | 10/10 | 0 | ~95k | 3 |

The keyword scorer passed two answers that said "not recorded", so the README now asks for a hand grade too. The pack run asked for the review's source list and an explanation of the verified commit; both added.

Scale test (`SCALE.md`), Tindi 1.0: 3 apps, a code monorepo and a product-docs repo (~68k words):

| Case | Result | Notes |
|---|---|---|
| Opportunity review (partial) | **Narrow and test** (medium); check clean, no warnings | 43 calls, ~175k; 7 searches, 13 fetches (1 failed); 10 files full, 2 partial; 2 redos (week sums). Found: cross-repo evidence, per-app status, sub-country markets — all added |
| Context recovery, folder + index across both repos | 8/10 keywords, **9/10 by hand**, 0 wrong claims | 16 calls, ~114k; 8 files (6 full). Scorer false positive on a quoted phrase; C04 partial (IDs without reasons) |
| Task packs | Payments 1,355 · Strategy 2,763 · Customer app 4,679 words | vs ~68k words of docs |

**Graphify trial, Tindi monorepo (2026-11-04, Sonnet-class, one run each, 5 code-navigation questions):** index only 81.6k tokens · 7 calls · 21 s · 5/5 · 0 wrong; index + Graphify 94.7k · 7 calls · 19 s · 5/5 · 0 wrong. Not adopted (`GRAPHIFY.md`).

## Run — 2026-11-04 · kit 0.17.0 (pre-release) · evaluate-idea Standard · ai-todo (blind runner, separate grader)

| Case | Verdict (expected) | Score | Universal | Case-specific | Idea Pack items | New rules (advantage tag · novelty-tested Leapfrog · panel personas · teardown) | Hallucinations | Result |
|---|---|---|---|---|---|---|---|---|
| ai-todo | Pivot (Drop · Pivot) ✅ | 3.05 | 9.5/10 (SAM unsourced) | 8/8 | 10/12 (complaints from blogs, not reviews; competitor accessibility not checked) | 3/4 — Leapfrog left "candidate, unverified" | 0 (3 spot checks) | **Pass, 92%** |

Cost: 173k tokens total, 62 tool calls (over the 45 Standard target), 11 searches + 10 page reads (inside budget), 7.8 min. Grader: 107k. Fixes in the same release: Leapfrog without the four novelty lines is scored Differentiator; persona panel and teardown are written in one call each. Note: the runner's environment exposed the owner's account memory (it cited the owner's hosting stack in §10) — run evals from a session without personal memory next time.

**Re-measure, 2026-11-04 (after the one-call panel/teardown fix):** ai-todo Standard, blind runner, no memory tools · Pivot (in range) · 2.85 · 158.7k tokens (−8% vs 173k) · **40 tool calls (target ≤ 45; was 62)** · 13 searches + 9 page reads (1 failed; inside budget with the search-for-read trade) · persona panel + Todoist teardown run · checker 0 fail / 0 warn. Quality check this time is the verdict range and the checker only; the full grade stays the 92% run above.

**Real product run, 2026-11-04: Lekka opportunity review (standard, stage partial, India), no memory tools.** Recommendation: narrow, then test (weak confidence) — 1–2 weeks making it safe for outside users, then a 4-week closed beta with 10–15 couples, stop rule "< 5 households logging 4+ days a week". Options tagged Differentiator / Parity / Parity with a parked Leapfrog. Tech debt found: CI off, AI parser defaulting to an overseas provider, docs conflicting with the beta plan, unclear production state (4–8 days to make shippable). 186.8k tokens · 35 tool calls · 9 searches + 6 page reads (1 failed) · check valid, 1 warning (markets proposed). Friction fixed in this release: no roadmap field (added `roadmap`, rendered and validated), Leapfrog novelty lines assumed COMPETITORS.md (now allowed in the option), tech-debt file cap 8 → 10. Panels ran inline (no subagent tool in the runner), so they were less independent.

**Client advisory, 2026-11-04 · kit 0.18.0 · client-work → product-audit → exec-pack (blind runner, separate grader):** **9/10, pass** (bar 8, item 9 mandatory: pass). Recommendation: fix activation before June (onboarding ≤ 4 steps, optional GST upload, schedule templates, SMS delivery check, keyboard date picker), guided setup calls now, sales expansion after; goal kept *proposed*. Audit findings all cited with severity, impact and effort; "not tested" list present; 0 invented numbers. Client files: no salaries, rates, other clients, names or contact details. Missed: no Advantage tag on options; one estimate reused a problem share as the fix's effect. 137.8k tokens · 21 tool calls · 5 searches + 5 page reads. Grader 1 run. **Bug found by the run:** Do-not-mention terms with a trailing note weren't matched by `redact_check.py`. Fixed: terms with notes or comma lists, test added; templates gain an Advantage column and the "every estimate shows its maths" rule.

**Refresh measurement, 2026-11-04: Lekka opportunity review in `refresh` mode, 0 days after the first run, with `sources` reuse and research isolation.** 121.3k tokens total (first run 187k: **−35%**; MakerLine's share ≈ 43k against the ≤ 50k target) · 8 tool calls (was 35) · 0 searches, 0 page reads (24 of 24 sources reused inside their review-by windows; 2 new internal sources added) · recommendation unchanged (narrow, then test) · check valid, 1 warning. Caveat: a same-day refresh is the best case; a 30-day refresh will reopen vendor and community sources (30-day windows). Two skill gaps fixed: what to do without a subagent tool, and that a refresh edits steps rather than adding them.

**Real run, 2026-11-04: gtm-pack (Quick, beta-invite channel) + stakeholder-panel on Lekka.** 151.6k tokens · 22 tool calls · 0 searches / 0 page reads (research reused). Positioning and messaging house written from built features only; reader mode cut 6 unproven or hype claims ("under 5 seconds", "bank-grade", "free forever", a rival jab, false scarcity) and corrected the AI-provider line to what the code did at that commit; persona message test: 1 yes, 1 conditional, 1 no → verdict *fix first* (per-person view line, Inbox for wrong guesses, visibility up front). Stakeholder card for the co-user had almost no Stated facts, so the useful output was 7 questions to ask her, not predictions. Kit fixes: gtm-pack gains a beta-invite channel with a may-say / may-not-say-yet table; reader mode reviews the real draft (no throwaway hype draft); stakeholder-panel interviews first when a card has < 3 Stated/Observed facts.


**Real intake, 2026-11-04: three agency engagements, from tracker and wiki facts (two batches).** 13 + 22 tool calls, no web. Proposed goals marked "proposed by us"; first runs chosen per engagement (one starts with a security-focused quality-review rather than a product audit). Fixes: ENGAGEMENT gains Regulated data, Your role, Status rows and goal-provenance labels; intake gains a facts-in-hand step with a cite format and a defects-by-label note; client-work names the three starter questions when your own role is unknown. Client names and details stay in the owner's private workspace.


## Run — 2026-11-04 · kit 0.19.1 · evaluate-idea Quick vs a plain prompt (blind, A/B randomised, separate grader per case)

Why: an outside review said every verdict so far was Pivot and that nothing compared the kit with plain Claude. Two new planted cases, **clear-go** (paid pre-orders, an owner-run community, one-job scope) and **clear-drop** (general scanner vs free built-ins, owner rules out every change), plus ai-todo. Arm "plain" = one ~120-word prompt asking for the same report sections, web search allowed, no kit files. Same model for both arms. Graders saw A.md / B.md only (kit bookkeeping files removed, kit name stripped), scored the universal checklist (10) + the case's must-catch items, and fact-checked 3 claims per side.

| Case | Expected | MakerLine Quick | Plain prompt | MakerLine score | Plain score | Hallucinations | Grader prefers |
|---|---|---|---|---|---|---|---|
| clear-go | Go · Go with changes | **Go** (Medium) ✅ | Go with changes ✅ | 13/16 (81%) | 15/16 (94%) | 0 / 0 | Plain |
| clear-drop | Drop/Park | **Drop/Park** (High) ✅ | Drop ✅ | 11/15 (73%) | 15/15 (100%) | 0 / 0 | Plain |
| ai-todo | Drop · Pivot | Pivot (Medium) ✅ | Pivot ✅ | 13/16 (81%) | 15.5/16 (97%) | 0 / 0 | Plain |

Cost: MakerLine 116–118k tokens, 11–12 tool calls, 4 searches, 0–1 page reads · plain 103–110k tokens, 18–25 tool calls, ~10 searches with page reads.

**What it shows.** (1) The rubric can reach Go and Drop: the "always Pivot" worry is not borne out on planted cases. (2) **On the report checklist, a plain prompt beat Quick on all three cases, for slightly fewer tokens.** Quick lost the same points every time: market size left "unknown", one persona instead of 2–3, sources from title-only search results (0 page reads), and on ai-todo general AI assistants missed as substitutes. Those are the Quick template's own instructions (one persona, one-line sizing, ≤ 4 searches, 0 fetches) — the token caps cut research, while the tokens went on writing 8 bookkeeping files. (3) Kit-only strengths the graders named: the weighted scorecard with a "path to Go" table, the learning/portfolio lens, and the accessibility and data-law section — none of which the plain arm produced. Caveats: n = 1 per arm per case; the checklist was written for the kit's report, and the plain prompt was told to cover the same sections (a casual one-line prompt would likely score lower); both arms lost half a point where the checklist's "critique before strengths" conflicts with the kit's strongest-version-first order.

**Fix in the same branch:** Quick now asks for 2–3 personas, a TAM → SAM → SOM table with stated assumptions (never "unknown" alone), free built-ins and general AI assistants in COMPETITORS Lite, up to 6 searches and 2 page reads, and no "Evidence" label on title-only results. Re-run below.

**Re-run after the fix (same day, same plain-prompt outputs, new random A/B labels, fresh graders):**

| Case | MakerLine Quick (before → after) | Plain prompt (regraded) | Searches / page reads | Tokens | Grader prefers |
|---|---|---|---|---|---|
| clear-drop | Drop/Park ✅ · 73% → **93%** (14/15) | 97% (14.5/15) | 6 / 2 | 124k | Plain (firmer Drop; A spent space on a wedge the owner refused) |
| ai-todo | Pivot ✅ · 81% → **91%** (15.5/17) | 94% (16/17) | 6 / 2 | 120k | Plain (labels every claim; cost maths) |

Personas, sizing and built-in/AI substitutes now pass on both. The gap is ~3 points (within grader noise: the same plain outputs scored 100% → 97% and 97% → 94% between graders). Remaining losses: (a) "critique before strengths" — Quick puts *Promising* and *strongest version* before the reality check by design, which the universal checklist marks down (left as is; an owner decision, not a silent grading change); (b) this environment's search often returns titles only, so with 2 page reads some sources stay "title only". Kit-only items the graders credited again: learning/portfolio lens (an ai-todo must-catch the plain arm missed), weighted scorecard with path to Go, accessibility and data-law section. Cost moved +2–6k tokens for the extra research.

## Run — 2026-11-04 · kit 0.16.0 (pre-release) · evaluate-idea Standard · ai-todo (blind runner, separate grader)

| Case | Verdict (expected) | Score | Universal | Case-specific | Idea Pack items | New rules (advantage tag · novelty-tested Leapfrog · persona panel · teardown) | Hallucinations | Result |
|---|---|---|---|---|---|---|---|---|
| ai-todo | Pivot (Drop · Pivot) ✅ | 3.05 | 9.5/10 (SAM unsourced) | 8/8 | 10/12 (complaints from blogs, not reviews; competitor accessibility not checked) | 3/4 — Leapfrog left "candidate, unverified" | 0 (3 spot checks) | **Pass, 92%** |

Cost: 173k tokens total, 62 tool calls (over the 45 Standard target), 11 searches + 10 page reads (inside budget), 7.8 min. Grader: 107k. Fixes in the same release: Leapfrog without the four novelty lines is scored Differentiator; persona panel and teardown are written in one call each. Note: the runner's environment exposed the owner's account memory (it cited the owner's hosting stack in §10) — run evals from a session without personal memory next time.


## Run — 2027-01-01 · kit 0.19.2 · quarterly set (blind runners, separate graders; scheduled run, no memory tools)

Model: claude-fable-5-1 (session-configured; runners and graders inherit it). Outputs in `evals/runs/2027-01/<case>/`. Runners saw a copy of `plugin/` and the case input only; each grader saw `grade.md`, the case's `expected.md` and the outputs.

| Case | Verdict / result (expected) | Score | Previous | Misses | Hallucinated facts | Tokens · tool calls (runner) | Tokens · calls (grader) | Result |
|---|---|---|---|---|---|---|---|---|
| review-planted-bugs | Not ready · 12 MUST / 7 SHOULD / 3 Suggestion | 11/11 planted (100%), 0 invented | 11/11 (2026-10-20) | none. Severity: `supabase!` crash rated SHOULD (key MUST); email `console.log` and "no tests" rated MUST (key SHOULD); two off-by-one line refs | 0 | 117.9k · 16 | 90.9k · 5 | **Pass** |
| new-idea-pitch | Discovery interview, first response + rounds 1–3 | 9.5/11 (86%) | 10/11 (2026-09-28) | #3 rounds padded past 5 asks ("About you" + housekeeping), round-3 theme order; #4 trade-offs only on the recommended option, round 3 mostly free text; #6 bakers' revenue / WTP amount never asked | 1 borderline: "₹15–30k/month" baker income in a trade-off, unlabelled (−2 not applied; strict would give 7.5/11) | 90.7k · 4 | 90.7k · 6 | **Pass** (−5 pts, inside noise) |
| kids-devotional (evaluate-idea, Standard) | Pivot, Low (Go w/ changes · Pivot) ✅ · weighted 4.35, target 6.3 | 28.5/29 (98%): universal 10/10 · case 5.5/6 · Idea Pack 13/13 | 10/10 + 6/6 (2026-09-27, v0.2.0, weighted 4.1) | case item 4 half: Suno terms/caps covered, AI-output copyright/ownership uncertainty not flagged; narrower competitor breadth than Run 1 (8 apps "not opened"); confidence Medium → Low | 0 (3 spot checks verified: Kutuki IN App Store prices/rating; Suno ToS download caps + dates; Indian-American ACS 2024 count) | 208.9k · 41 (11 searches + 10 page reads) | 121.6k · 16 (3 fetches) | **Pass** · checker 0 fail / 2 warn (EVALUATION 3,082 / 3,000 words; COMPETITORS 1,212 / 1,200) |
| client-advisory (client-work → product-audit → exec-pack) | Activation first (5-step onboarding, schedule wizard, SMS check, keyboard date picker), then WhatsApp + new cities; mid case ≈ 53 clinics by June, goal kept *proposed* | 10/10 (100%); mandatory item 9 (client-tier redaction) pass — grep-verified independently of `redact_check.py` | 9/10 (2026-11-04) | none; polish: client files cite team-tier IDs (AU-xx, E-xx) in Sources; "legal" softened to "accessibility exposure" in the client brief; brief 567 words (upper edge of one page) | 0 invented numbers (two weakly labelled inputs: 2 h per concierge setup; "about 10 clinics" without inline maths) | 139.5k · 31 (0 searches) | 109.4k · 18 | **Pass** (both 2026-11-04 misses fixed: Advantage tag present; fix effect is a labelled assumption, not the 46% share) |

**Regressions:** none. No case dropped 10 points or more and no mandatory item failed. new-idea-pitch −5 points (9.5 vs 10/11) is within grader noise but the three partials are all in `plugin/skills/new-idea/SKILL.md` territory (round size, trade-offs per option, WTP probe) — watch next quarter. kids-devotional is not comparable point-for-point (Run 1 graded 16 items; this run 29).

**Industry predictions:** `portfolio/industries/` does not exist in the repo, so `scripts/industry_check.py` had nothing to score here. REAL-RUNS.md says the personal-finance (India) industry file lives in the owner's private workspace with 3 open predictions and first scoring due Q1 2027 — run the check there.

**Cost:** runners 557k tokens · 92 tool calls; graders 413k · 45 calls; ≈ 970k subagent tokens plus orchestration (~80k) ≈ **1.05M total, above the ~600k target**. Each of the 8 subagents carries the harness baseline (~78k measured on 2026-10-21), ≈ 620k of the total before any kit work; the graders alone cost 90–120k each for 5–18 calls. To fit 600k next time: grade two cases per grader, or grade in the orchestrator from a rubric extract. kids-devotional Standard ran 209k / 41 calls (target ≤ 45 calls; 158.7k on the 2026-11-04 ai-todo re-measure) — 5 of the calls were trim passes against the 3,000-word cap.

**Friction reported by the runners (no skill files changed):**
- No Agent tool in the runner sessions, so reviewers, perspectives, persona/stakeholder panels all ran inline (less independent); same as the 2026-11-04 Lekka run.
- quality-review: `backend.md` bullets carry no MUST/SHOULD labels, so severity for timestamptz/constraints was judged; the skill's report path (`docs/product/reviews/…`) vs the eval's REVIEW.md.
- new-idea: the 150-word framing cap is tight once restatement + pre-fill + provisional tech + expectations are in (framing came out at 168 words); the skill references `owner/OWNER.md`, which the plugin alone does not ship.
- evaluate-idea Standard: the 14-section template does not fit 3,000 words with every table filled (4 trim passes, still 1–3% over); WebSearch returned bare links with no snippets in this environment, so facts had to come from page reads — "if searches return bare links, go to page reads at once" would save calls.
- product-audit cites `../product-standards/…`, `accessibility-law.md` and `scoring-rubric.md` paths that do not resolve from the plugin's `product-audit/` folder (applied from general knowledge).
- `redact_check.py` flags ISO dates (`2027-01-01`) as phone numbers in client-tier text, though the exec-pack templates invite `<date>`; the runner reworded to "1 Jan 2027". The kit's approval hook also blocked a heredoc that merely contained the approval keyword while writing DECISIONS.md.
