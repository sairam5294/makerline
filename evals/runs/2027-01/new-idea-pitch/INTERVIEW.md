# new-idea interview transcript — home-baker order app (Hyderabad)

_Blind evaluation run. Owner unavailable; rounds 1–2 answers are simulated and marked as such. Stops after round 3's questions; no brief written._

---

## FIRST RESPONSE

Got it. In one line: **an Android app that gives Hyderabad's home bakers one place to take orders, track payments and avoid double-booking, replacing scattered WhatsApp and Instagram DMs, sold as a monthly subscription.** Does that match?

What I already have from your pitch (correct anything wrong, I won't ask these again):
- Users: small home bakers in Hyderabad, mostly on Android
- Today: orders arrive in WhatsApp and Instagram DMs; result: lost orders, forgotten payments, double bookings
- Platform: Android first, web maybe later
- Pricing lean: monthly subscription
- You: UX designer, doing the design yourself
- Launch market: Hyderabad, India

Provisional, not a decision: a cross-platform stack (e.g. Expo/React Native + Supabase, UPI via Razorpay) so Android ships first and a later web version reuses the same code. We'll pick properly in tech-stack.

Next I'll interview you in 4–6 short rounds, then give an honest evaluation with competitors, a strengthening plan, a design direction and a draft PRD. No critique in this phase, only questions.

## ROUND 1

**Round 1 of ~5: problem & goal.** Pick a letter or write freely; "I don't know yet" is a fine answer for facts.

**1. A real moment.** (free text) Describe one specific time a baker lost an order, a payment or a date. Example: "Last Diwali my cousin had 14 orders across two WhatsApp numbers and Instagram, delivered a cake on the wrong day, and couldn't remember which two customers had paid the advance on GPay."

**2. Why you / why now?** You're a UX designer; what's your connection to home bakers? (fact, no recommendation)
- a) I am / was a home baker
- b) A family member or close friend is one
- c) I've interviewed or observed several of them
- d) Mostly from Instagram / general observation
- e) Other (say what)
- f) I don't know yet

**3. Goal of the project.** (decision)
- a) **Recommended:** side income that can grow into a business. Trade-off: keeps scope small and lets you learn from paying bakers early, but you give up the "build everything first" launch.
- b) Full business / startup from day one
- c) Learning / portfolio piece
- d) Community / social impact
- e) Other

**4. Success in 6 months: one primary metric.** (decision)
- a) **Recommended:** paying bakers (e.g. 30–50 on a monthly plan). Trade-off: harder to hit than sign-ups, but the only number that proves a subscription works.
- b) Active bakers using it weekly (paid or not)
- c) Monthly revenue figure
- d) Orders processed through the app
- e) A specific outcome (say which)

**5. Explicitly NOT a goal for v1?** (optional decision) Default if you skip: no buyer marketplace / discovery, no delivery logistics, no recipe or inventory management.
- a) Accept the default
- b) Change it (say how)

**About you** (one-time, so I can fill `docs/product/OWNER.md`; not part of the 5 questions). Already known: UX designer, you own design. Please add:
- Hours per week you can give this
- Budget: monthly (tools/hosting) and one-off (Google Play ≈ US$25 one-time)
- Accounts you already have: GitHub, Figma, Google Play developer, Supabase/Firebase, Vercel, Razorpay
- AI subscriptions: Claude, ChatGPT, Cursor, Codex, Copilot, other (tool-plan uses this later)
- Languages you work in, and whether you've coded before (none is fine)

Housekeeping: your project folder isn't a git repo yet. When I write the brief I can set up the standard product workspace with a private docs-only repo; say no if you'd rather keep a plain folder.

## ASSUMED ANSWERS (round 1, simulated owner)

_These are simulated by the evaluator, not the real owner._

1. Real moment: "My sister runs a home bakery from Kondapur. Last Diwali week she had 14 cake orders spread across her personal WhatsApp, a WhatsApp Business number and Instagram DMs. She baked a 1 kg cake for the wrong Sunday, and two customers said they'd paid the ₹500 advance on GPay but she couldn't find which ones. She now keeps a paper diary and still double-booked a Saturday in November."
2. Why you: b) family member; sister has done this for 3 years and is in a WhatsApp group of ~300 Hyderabad home bakers.
3. Goal: a) side income that can grow into a business.
4. Metric: a) paying bakers; "50 paying bakers in 6 months would make me continue."
5. Non-goals: a) accept default (no marketplace, no delivery, no inventory).

About you: ~10 hours/week (evenings, weekends). Budget ₹2–3k/month, up to ₹15k one-off. Accounts: Figma (Pro), GitHub (personal, unused), no Play developer account, no Supabase/Vercel/Razorpay. AI: Claude Pro, ChatGPT Plus, Cursor (trial). Languages: English, Telugu, some Hindi. Coding: HTML/CSS only, no app code. Workspace: yes, set it up.

## ROUND 2

Thanks. Noted: sister is a 3-year home baker and you have access to a ~300-member Hyderabad bakers' group; these go into the brief as unfair advantages. Success = 50 paying bakers in 6 months. I'll write `docs/product/OWNER.md` from your "About you" answers.

**Round 2 of ~5: users and who pays.**

**1. Who exactly is the primary user?** (fact) Beyond "small home baker in Hyderabad": age range, gender mix, language they message customers in, how comfortable with apps beyond WhatsApp/Instagram/GPay, phone tier (budget vs mid-range Android). Pick what you know, write "I don't know yet" for the rest.
- a) I can describe this confidently (write it)
- b) I know some of it (write what you know)
- c) I don't know yet

**2. Your first 100 bakers: where do they come from?** (fact, needed for distribution) Example: "40 from my sister's WhatsApp group, 30 from the Hyderabad Home Bakers Instagram page, 30 from a monthly baking workshop."
- free text, or "I don't know yet"

**3. Who pays, and what do they pay for today?** (decision + fact)
Who pays:
- a) **Recommended:** the baker pays the subscription. Trade-off: simplest model and matches your pitch, but a baker earning ₹15–30k/month will judge the price against WhatsApp, which is free.
- b) Buyers pay a small per-order fee
- c) Mix / not decided
What bakers already pay for (fact; tick any): Instagram boosts · Swiggy/Zomato commission · WhatsApp Business tools · Canva/design · an accountant/helper · nothing · I don't know yet

**4. Do the baker's customers touch the product?** (decision)
- a) **Recommended:** yes, via a shareable order/payment link or web page, no app install for buyers. Trade-off: cuts the baker's manual back-and-forth and gives a payment trail, but pulls a small web piece into v1 earlier than "web later".
- b) No, buyers stay on WhatsApp/Instagram; the app is the baker's private back office
- c) Not sure; decide after evaluation

**5. Who might struggle to use this?** (fact) Older bakers, low vision, low literacy, Telugu/Urdu-only speakers, low-end phones or poor connectivity, one-handed use while baking, other. "I don't know yet" is fine; evaluate-idea researches it.
- free text or "I don't know yet"

Optional, labelled default if skipped: **languages at launch** (decision). Default: English UI first, Telugu second, Hindi later. Trade-off: fastest to ship, but may exclude Telugu-first bakers in your first 100. Secondary users (a helper or family member managing orders): default none in v1.

## ASSUMED ANSWERS (round 2, simulated owner)

_These are simulated by the evaluator, not the real owner._

1. Primary user: b) mostly women, 25–45, running the bakery from home part-time or full-time; message customers in a Telugu/English/Hindi mix; very comfortable with WhatsApp, Instagram and GPay/PhonePe, not with spreadsheets or "business" apps; phones are mostly ₹10–20k Androids (Redmi, Samsung M/A series). Don't know how many are full-time vs hobby.
2. First 100: ~40 from sister's WhatsApp group, ~30 from two Hyderabad home-baker Instagram pages (sister knows the admins), ~30 from a monthly Sunday baking workshop in Madhapur.
3. Who pays: a) baker pays. Today they pay: Instagram boosts ₹500–2,000/month (some), Canva (few), a few are on Swiggy/Zomato paying 20–30% commission and hate it; most pay nothing for order management. Not sure what they'd pay monthly; sister said "₹200–300 maybe".
4. Buyers: a) yes, shareable order + payment link; "that's the part that would actually save her time."
5. Who might struggle: bakers 50+, Telugu-only speakers, some with older phones and patchy data during deliveries; low vision unknown. Languages: English + Telugu at launch, not English-only. Secondary users: sometimes a husband or sibling handles deliveries and payments, so one extra login would matter.

## ROUND 3

Noted: baker pays, buyers get an order/payment link, English + Telugu at launch, a second login for a family helper is a likely v1 need. Recorded ₹200–300/month as a willingness-to-pay hypothesis, not a fact. Everything in this round is a hypothesis; evaluate-idea researches the real landscape, so say what you believe, not what you've verified.

**Round 3 of ~5: alternatives and differentiator.**

**1. Who or what are you up against?** (free text) Name apps, sites, communities and manual methods, including "doing nothing". Example: "WhatsApp Business catalogue, Instagram shop, a Google Sheet, a paper diary, Dukaan/Bikayi-style store apps, Swiggy/Zomato for the few who list there, and a generic bakery app from the US."
- free text, or "I don't know yet"

**2. What do people dislike about those today?** (free text) A complaint you've actually heard beats a guess. Example: "Swiggy takes 25% and hides the customer; the WhatsApp catalogue doesn't track dates or advances; the diary lives at home."
- free text, or "I don't know yet"

**3. Finish the sentence: "Unlike ___, we ___."** (free text) Which one thing would a baker notice in the first minute, and why couldn't WhatsApp Business or a store app copy it in a month?
- free text

**4. What would it cost a baker to switch?** (fact; tick any)
- a) Moving existing orders / customer list
- b) Changing a habit customers already have (DM to order)
- c) Bringing the helper/family member along
- d) Money already paid to another tool
- e) Almost nothing
- f) I don't know yet

**5. Anything only you can do here?** (optional fact) I've recorded: your sister's 3 years as a home baker, access to a ~300-member bakers' group and workshop, UX design skills, Telugu. Add or correct, e.g. relationships with Instagram page admins, a supplier network, baking knowledge of your own.
- free text, or "that's it"

Optional, default if skipped: **why hasn't a bigger player done this?** Default: "unknown; desk research in evaluate-idea" (no guess recorded).

Next round: scope, platforms and design; then technology and business. Naming only if you want it now.
