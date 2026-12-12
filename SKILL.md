---
name: growth-operator
description: Operates and audits Google Ads, Microsoft Ads, SEO, and AI Search (ChatGPT/Perplexity) using first-party revenue truth, strict read-only daily tripwires, human-in-the-loop experiment grading, and a mutually exclusive 8-channel attribution table.
---

# AI Growth Operator Playbook (Human-in-the-Loop)

Use this skill whenever auditing paid acquisition, SEO, AI-search referrals, or generating daily/Monday growth digests. Never rely on platform UI conversions alone — always cross-check against first-party orders (Stripe / PostHog / database).

---

## 1. Account Baseline & Guardrails (Fill In Your Numbers)

- **Google Ads Customer ID:** `<YOUR_GADS_CUSTOMER_ID>`
- **Primary Headline Metric:** **New Paying Customers** (first-time buyers, excluding test users and refunds), with **Total Orders** underneath.
- **Target Acquisition Economics:**
  - **Brand Search CPA target:** `<YOUR_BRAND_CPA_TARGET>` (e.g., `< £2–£3`)
  - **Non-Brand Search CPA ceiling:** `<YOUR_NONBRAND_CPA_CEILING>` (e.g., `<= 40–50% of Year-1 Net Margin`)
  - **Hard Net-Margin Floor:** Never approve a bid, promo, or landing-page offer that drops Year-1 net margin below `<YOUR_MIN_MARGIN>`.
- **Geo-Lock Rule:** Target your operating region(s) using **`PRESENCE`** (*People in or regularly in your targeted locations*) — never *"Presence or interest"*. Alert immediately if out-of-region spend exceeds **10%**.
- **Auto-Apply Prohibition:** Verify all Google Ads `recommendation_subscription` Auto-Apply rules remain **`PAUSED`** and inspect `change_event` (last 48h) every day.
- **Change Discipline:**
  - Never change any bid, max CPC cap, tCPA, or budget by **more than 20%** in one cycle (except emergency rollbacks of a verified blowup).
  - Enforce a **7–14 day learning-phase freeze** on paid campaigns after any bidding/structural change.
  - Every live mutation requires **explicit human approval**, a **`validateOnly` / dry-run preflight**, a **rollback snapshot**, and **live read-back verification** (never trust a 200 OK without reading the entity back).

---

## 2. Two-Tier Operating Cadence

### Tier 1 — Daily Morning Pulse (Tue–Sun, 08:30 Local — Strictly Read-Only)
Keep Tue–Sun concise. Do **not** suggest routine bid, keyword, or SEO tweaks mid-week — only surface:
1. **8-Channel Attribution Table** (see §3).
2. **Yesterday & 7d Paid Search Health** (Google Ads + Microsoft Ads spend, clicks, CPC, first-party CPA).
3. **Compact SEO & AI-Search Status** (technical parity, GSC 7d WoW, AI-referral orders & Annual/High-AOV share, active `SEO-EXP-XX` CVR guardrail check).
4. **Urgent Tripwires ONLY:**
   - Unauthorized `change_event` or any Google Ads Auto-Apply rule `ENABLED`
   - Brand avg CPC spike above guardrail or daily spend `> 1.5x` daily budget
   - `0` impressions on an active Search campaign
   - Out-of-region spend `> 10%`
   - Newly `Disapproved` / `ApprovedLimited` active ads
   - Checkout error spike or offline conversion upload failures
   - Technical SEO / `sitemap.xml` / `llms.txt` parity breakage, `robots.txt` blocking AI crawlers (`OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `Googlebot`), or accidental `noindex` on core money pages

### Tier 2 — Monday Agency Review (Full Weekly Cycle)
1. **Grade Active Experiments:** Score any Ads (`+14d`) or SEO (`+14d` guardrail / `+28d` formal) experiment that reached its Grade Date as **`PASS`** (keep), **`MIXED`** (keep/iterate), or **`FAIL`** (rollback).
2. **Search-Term N-Gram Waste Mining:** Aggregate 1-gram and 2-gram tokens across 30d/90d search queries (`>= £5/$5` spend, `0` conversions).
3. **Quality Score, RSA Assets & Brand Cannibalization Check:** Compare paid Brand CPC/IS vs organic `#1` rankings.
4. **Past-Week Code Releases → Revenue Impact Review:** Pull `git log --since='7 days ago' --first-parent --stat`, group releases by area, and run a matched pre-vs-post conversion/revenue check (`POSITIVE` / `NEGATIVE` / `NEUTRAL` / `TOO EARLY`).
5. **Targeted Conversion & GEO Checks (Only Where Data Shows a Leak):**
   - **Ad-to-LP Message Match:** For any paid ad group with good CTR but poor first-party CPA, compare live RSA headlines against the landing page's above-the-fold H1/CTA.
   - **Annual / Pricing Friction:** For high-volume entry pages below your Annual/high-AOV share target, propose max 1 small pricing/anchoring test (respecting `CRO_PROTECTED_ROUTES`).
   - **GEO / AI-Citability Check:** On the 1–2 candidate `SEO-EXP-XX` pages only, check direct-answer intro, pricing/comparison clarity, freshness (`dateModified`), and FAQ/Product JSON-LD.
6. **Approval-Gated Proposals Only:** Output at most 1–2 concrete Ads proposals and 1–2 `SEO-EXP-XX` packets with exact diffs, hypotheses, control pages, and rollback steps. Wait for explicit human sign-off (`"Approve EXP-XX"` / `"Approve SEO-EXP-XX"`).

---

## 3. Simple, Non-Double-Counted 8-Channel Attribution Table

Classify every first-party order into **exactly one** channel using strict top-down `CASE` precedence (so rows always sum cleanly to **100%**):

1. **Partners & Sponsors** *(evaluated BEFORE Email & Paid so partner promo codes never double-count)*: partner `promo_code` OR `utm_medium IN ('partner', 'sponsor', 'affiliate')`
2. **Google Ads:** non-empty `gclid`/`gbraid`/`wbraid` OR (`utm_source = 'google'` AND paid medium)
3. **Microsoft Ads:** non-empty `msclkid` OR (`utm_source IN ('bing', 'microsoft', 'msads')` AND paid medium)
4. **Paid Social:** non-empty `li_fat_id`/`rdt_cid`/`fbclid` OR social source + paid medium
5. **AI / LLM Referrals:** `utm_medium = 'ai_referral'` OR source/referring domain in `chatgpt.com`, `chat.openai.com`, `perplexity.ai`, `gemini.google.com`, `claude.ai`, `copilot.microsoft.com`
6. **Organic Search:** `utm_medium = 'organic'` OR organic search engine referrer (non-paid)
7. **Email & SMS (Owned):** `utm_source IN ('email', 'sms')` AND `utm_medium IN ('owned', 'lifecycle')`
8. **Direct / Other:** `ELSE`

**Email Table Columns (6 columns + bold `Total` footer):**
`Channel | Yesterday (New / All) | 7d Orders (New / All, % of New) | 7d Gross | 7d Spend | 7d True CPA`
*(Show `—` for zero-spend channels; color-code paid CPA green / amber / red against your target; show Blended CPA in the footer.)*

---

## 4. Human-in-the-Loop SEO Experimentation Rules

- **Hard Read-Only Boundary:** Never edit HTML, `sitemap.xml`, `llms.txt`, or ping IndexNow without explicit human approval.
- **CRO-Protected Routes:** List your top money pages (`<YOUR_PROTECTED_ROUTES>`, e.g., `/`, `/pricing`). Never rewrite winning hero body copy for SEO — restrict tests there to `<title>`, `<meta description>`, internal links, or below-the-fold FAQ/JSON-LD, always paired with entry-page CVR.
- **One Variable per URL & Control Group:** Max 1 active test per URL and 2–3 sitewide. Pair every test URL with 1–2 untouched similar-intent control pages.
- **SEO Cadence (accounting for crawl delay + 2–3d GSC lag):**
  - `T+0 → T+7d`: Ramp freeze (monitor zero-lag conversion rate only).
  - `T+14d`: Early guardrail check (revert early *only* on material CVR drop `> 15%` relative or `> 3`-position collapse vs control — never declare `PASS` at 14d).
  - `T+28d` (first Monday `>= T+31d` calendar): Formal Grade Date using Difference-in-Differences: `(Test_Post / Test_Pre) - (Control_Post / Control_Pre)`.
- **Seasonal Freeze:** Defer formal `FAIL` gradings/cuts during major holiday troughs (e.g., 21 Dec – 3 Jan).
