# BharatCRM

WhatsApp-first CRM for T2/T3 India founders.

> "All my customers are on WhatsApp. If I put them in a CRM I still have to message them on WhatsApp — what's the point?"

India has 2.1 lakh DPIIT-recognised startups. 80% have fewer than 20 employees. 94% use WhatsApp as their primary sales tool. Every existing CRM was built for a 50-person sales team in a metro office. BharatCRM is built for Ramesh in Jaipur who manages 80 wholesale customers from his phone.

---

## The Problem

T2/T3 founders run their entire sales operation via WhatsApp and memory for 12-18 months. Then the system breaks.

**Five inflection points where it fails:**

| Trigger | What Breaks |
|---|---|
| 50+ active leads | WhatsApp list becomes unmanageable. Leads get buried. |
| First sales hire | Cannot hand over a system that lives in the founder's head. |
| Investor due diligence | Cannot produce conversion rate or pipeline value. |
| Customer base over 100 | Repeat purchase tracking impossible. Follow-ups missed. |
| Growth plateau | No analytics to identify where deals are being lost. |

**The numbers:**
- 83% of T2/T3 founders miss at least one follow-up per month
- 71% believe they are "too early for a CRM" — while actively losing deals
- Average revenue lost to missed follow-ups: Rs. 47,000 per year per 50-lead founder
- Formal CRM adoption rate: 6% (almost entirely metro-returned or sales co-founder led teams)

**Why existing CRMs fail:**

| Failure | Who Does It |
|---|---|
| English-only UI | All 8 major competitors |
| Desktop-first architecture | Salesforce, HubSpot, Zoho, Freshsales, LeadSquared |
| WhatsApp as a paid add-on | Zoho, Freshsales, HubSpot, Kylas |
| Team-centric UX (manager reviewing team pipeline, not solo founder) | Salesforce, HubSpot, Freshsales, Pipedrive |
| Time-to-first-value over 45 minutes | All 8 competitors |

**The white space:** No existing CRM is WhatsApp-native as the primary interface, available in Hindi and 5 other Indian languages, designed for a solo founder, INR-priced with a generous free tier, and activatable in under 4 minutes. That gap is BharatCRM.

---

## The Users

Five founder archetypes, all T2/T3 India, all sub-20 employees:

**Ramesh Agarwal, 34, Jaipur — B2B Electronics Wholesale.** 80+ B2B customers. Hindi-only in business. Loses repeat orders because he cannot track when he last spoke to each customer. Trigger: lost a Rs. 1.8L repeat order because he forgot to follow up for 3 weeks while travelling.

**Priya Nair, 28, Kochi — D2C Fashion (Instagram + WhatsApp).** Enquiries arrive on Instagram and WhatsApp simultaneously. No single view of who enquired vs who bought. Trigger: a customer said "I messaged you last week but you never replied" — she had no record of the message.

**Suresh Patil, 42, Satara — Agritech Input Supply.** 150+ farmer customers across 5 talukas. Physical diary only. Core fear: customer data leaking would destroy 20 years of community trust.

**Vikram Reddy, 26, Visakhapatnam — B2B SaaS (HR Tech).** NIT engineer. Evaluated 4 CRM tools. Has Notion + Airtable + Slack + Superhuman — none integrated, none current. First sales hire quit citing "no clear system."

**Meena Sharma, 38, Indore — K-12 EdTech.** 3 WhatsApp groups, 200 parents. Lost Rs. 4.5L in renewal revenue in one term because follow-ups were missed.

---

## The Solution

BharatCRM is a WhatsApp-first CRM where founders sign up, capture leads, receive daily follow-up reminders, send automated messages, view a 4-metric dashboard, and collect payments — all via WhatsApp and a companion Android app.

**Six core features:**

| Feature | What It Does | Pain It Fixes |
|---|---|---|
| WhatsApp Onboarding | Message BharatCRM number, OTP, language select, app link — live in under 4 minutes | Too-early belief, language friction, identity conflict |
| Lead Capture (3 methods) | Share personal link in WhatsApp, show QR code, or import WhatsApp contacts | WhatsApp-as-CRM inertia, mobile-first mismatch |
| Stage-Based Auto Messages | Lead moves stage, pre-written WhatsApp message auto-sent in founder's chosen language | Language friction, follow-up discipline |
| Daily 9AM Reminder | WhatsApp message listing every lead due today with Call and Message buttons | Core fix for "too early" belief |
| 4-Metric Dashboard | New Leads, Follow-Up Leads, Dead Leads, Closed Leads — count + Rs. value, always live | Makes the invisible cost of no-CRM visible |
| Auto Payment Link on Close | Mark Closed Won, Razorpay/UPI link auto-sent to customer via WhatsApp | Revenue tracking, removes payment friction |

---

## Key Decisions

**1. WhatsApp-primary, not WhatsApp-integration**

Every competitor treats WhatsApp as a bolt-on. BharatCRM's onboarding starts in WhatsApp — the founder never opens an app to begin. The insight from research: founders who believe CRM is "not for them" will abandon a signup form. They will not abandon a WhatsApp reply.

*Tradeoff:* Deep dependency on Meta's WhatsApp Business API. Policy changes, template approval delays, or API pricing changes are existential risks.

**2. Winning hypothesis: "We're too early for CRM" — not language or cost**

Research identified 10 adoption barriers. Language friction (72% prevalence) and mobile-first mismatch (68%) felt like obvious targets. The analysis showed they were downstream of the core belief: "I don't need a CRM yet." Solving language and mobile without addressing the belief first would produce trials, not adoption.

The scoring model used: prevalence, urgency, fixability, and how many of the five founder archetypes it affected. The "too early" belief was the only hypothesis that scored highest on all four dimensions and — critically — solving it directly weakened every other barrier. Language friction becomes a delight feature once a founder has seen their deal-loss data. Cost objections evaporate once ROI is visible. No other hypothesis had that cascade effect.

The deal-loss calculator in onboarding (step 9: "You probably lost Rs. X last month to missed follow-ups") directly attacks the belief with the founder's own data.

*Tradeoff:* The calculator requires the founder to input estimates. If the estimate is low, the moment of truth falls flat.

**3. Android-first, not cross-platform**

95% of T2/T3 founders operate on Android (Rs. 8,000-25,000 devices). iOS is under 5% in this segment. Building React Native cross-platform would add 40% to engineering cost for less than 5% incremental reach.

*Tradeoff:* Closes out metro-returned founders who use iPhone — a segment that is tech-forward and would generate strong word-of-mouth.

**4. 4-metric dashboard, not full analytics**

Existing CRMs show 20+ metrics. T2/T3 founders who are phone-first have no mental model for pipeline analytics. Four metrics only: New Leads, Follow-Up Leads, Dead Leads, Closed Leads. Every metric maps to a single action the founder should take today.

*Tradeoff:* Vikram Reddy (the engineer archetype) will find this too simple. He is an acceptable churn risk — the product is designed for Ramesh, not Vikram.

**5. INR pricing, generous free tier**

Cost was cited as a barrier by 58% of founders surveyed. But 74% agreed CRM was worth it once shown ROI. Cost is a proxy for "I haven't seen value yet." Free tier removes the financial risk from first adoption. Paid conversion happens after the deal-loss calculator moment.

*Tradeoff:* Free tier with WhatsApp API costs is expensive to subsidise. Unit economics only work if free-to-paid conversion exceeds 15%.

---

## What I Would Change

**Validate the deal-loss calculator with real numbers before building it.** The calculator is the most important moment in onboarding. It needs to be tested as a static WhatsApp message first — no app, no code. If it changes founder behaviour in a WhatsApp conversation, it will work in-product. If it does not change behaviour, the entire onboarding strategy needs rethinking.

**Add a Hindi-language user interview to every research round.** The document was built on 500 interviews but the insight quotes are all English. Founders thinking in Hindi will frame pain differently than founders who can articulate it in English. The framing of "We're Too Early" may be a metro-filter artifact.

**The data trust edge case (Suresh) needs a dedicated feature, not a footnote.** 61% of T2/T3 founders cited data privacy as a barrier. The current solution (AWS Mumbai region, DPDP compliance) is a back-end answer to a front-end trust problem. Suresh needs to see "Your data never leaves India" in the WhatsApp onboarding flow, not in a privacy policy.

---

## Stack

WhatsApp Business API (Meta Cloud API) · React Native (Android-first) · Node.js + PostgreSQL (AWS Mumbai) · Razorpay/PayU · AWS Lambda (serverless lead capture) · Redis (automation queue)

---

## Status

Concept. Product strategy complete. Not built.

This repo contains the complete product document: market research, competitor analysis, user journey, hypotheses, pain point prioritisation, solution spec, data model, edge cases, and GTM strategy.

---

[Anmoll Wadhwa](https://github.com/Anmoll-W) · [LinkedIn](https://www.linkedin.com/in/anmoll-wadhwa/)
