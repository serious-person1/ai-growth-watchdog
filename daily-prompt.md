# Daily Growth & Ads Watchdog Prompt (Tool-Agnostic)

Replace `<YOUR_REPO_PATH>`, `<YOUR_GADS_CUSTOMER_ID>`, and `<YOUR_EMAIL>` before running in Antigravity/Gemini, Claude Code, Codex, or cron.

---

Read `<YOUR_REPO_PATH>/.agents/skills/growth-operator/SKILL.md` (or `.claude/skills/growth-operator/SKILL.md`) and `<YOUR_REPO_PATH>/docs/growth-experiments-log.md`.

Run the Daily Growth & Ads Watchdog on Google Ads customer_id `<YOUR_GADS_CUSTOMER_ID>`.

**Hard safety boundary:** Strictly **read-only on live ads and website files** — NEVER mutate live Google Ads or Microsoft Ads bids, budgets, keywords, or ads, and NEVER edit site HTML, `sitemap.xml`, `llms.txt`, or ping IndexNow without explicit human approval. You may only write to `<YOUR_REPO_PATH>/docs/growth-experiments-log.md` and `/tmp/daily-growth-pulse.html`.

### 1. Google Ads (via Google Ads MCP)
Pull yesterday + 7d + 90d weekly campaign metrics, search terms (`search_term_view`), location spend share (`user_location_view`), ad policy status (`ad_group_ad`), last 48h changes (`change_event`), Auto-Apply status (`recommendation_subscription`), and conversion action health (`conversion_action`).

### 2. Microsoft Ads (optional — skip gracefully if not configured)
If you have a local read-only Microsoft Ads REST v13 audit script configured, run it for yesterday + 7d (30d on Mondays) to pull spend, clicks, impressions, editorial status (`Disapproved` / `ApprovedLimited`), and guardrail findings.

### 3. First-Party Attribution & 8-Channel Table (via PostHog Data Warehouse / Stripe)
Pull yesterday + 7d real first-party orders (excluding test users and refunds; joined to Stripe/subscription promo codes and click IDs/UTMs). Classify every order into **exactly one** of the 8 mutually exclusive channels in `SKILL.md` §3 (`Partners & Sponsors`, `Google Ads`, `Microsoft Ads`, `Paid Social`, `AI / LLM Referrals`, `Organic Search`, `Email & SMS (Owned)`, `Direct / Other`) so rows sum cleanly to **100%** with zero double-counting.

Render a clean, inline-CSS **6-column Channel Attribution Table** near the top of the digest:
`Channel | Yesterday (New / All) | 7d Orders (New / All, % of New) | 7d Gross | 7d Spend | 7d True CPA`
plus a bold **Total** footer showing Blended CPA, and a 1-line footnote for any overlap or excluded orders.

### 4. SEO & AI-Search Status (via Search Console in PostHog / GSC MCP)
Pull 7d vs prior-7d Search Console clicks/impressions/CTR, top landing page positions, and organic AI/LLM referral orders (`chatgpt.com`, `perplexity.ai`, `gemini.google.com`, `claude.ai`) with annual/high-AOV share.

### 5. Urgent Tripwires (Check Every Day)
Flag `[URGENT]` immediately if any of the following fire:
- Unauthorized `change_event` or any Google Ads Auto-Apply rule `ENABLED`
- Brand avg CPC spike above guardrail or daily spend `> 1.5x` daily budget
- `0` impressions on an active Search campaign
- Out-of-region spend `> 10%`
- Newly `Disapproved` / `ApprovedLimited` active ads
- Checkout error spike or offline conversion upload failures
- Technical SEO / `sitemap.xml` / `llms.txt` breakage, `robots.txt` blocking AI crawlers (`OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `Googlebot`), or accidental `noindex` on core money pages

### 6. Output Cadence
- **Tue–Sun (Concise):** Attribution Table, what worked yesterday, Paid Search health, compact SEO & AI-Search status (including 1-line CVR guardrail check on any active `SEO-EXP-XX`), and urgent tripwires ONLY. Do **not** suggest routine bid, keyword, or SEO changes mid-week.
- **Mondays (Full Agency Review):**
  1. Grade any Ads (`+14d`) or SEO (`+14d` guardrail / `+28d` formal control-group) experiment that reached its Grade Date (`PASS` / `MIXED` / `FAIL`) and update `docs/growth-experiments-log.md`.
  2. Run 30d 1-gram / 2-gram search-term waste mining (`>= 5` spend, `0` conversions).
  3. Pull past-7-day production releases via `git -C <YOUR_REPO_PATH> log --since='7 days ago' --first-parent --stat`, group them by area, and check pre-vs-post conversion/revenue impact (`POSITIVE` / `NEGATIVE` / `NEUTRAL` / `TOO EARLY`).
  4. Run 3 targeted leak checks only where data warrants it: ad-to-landing-page message match on weak-CPA ad groups, Annual/pricing friction on high-volume low-Annual entry pages, and GEO/AI-citability + JSON-LD on your 1–2 candidate `SEO-EXP-XX` pages.
  5. Propose at most 1–2 approval-gated Ads changes and 1–2 `SEO-EXP-XX` packets with exact diffs, hypotheses, control pages, and rollback paths — waiting for explicit human sign-off.

### 7. Delivery
Write the inline-CSS HTML digest to `/tmp/daily-growth-pulse.html`. If an email sender (mailer script or Gmail MCP) is configured, email it to `<YOUR_EMAIL>` with subject `Daily Growth & Ads Watchdog` (or `[URGENT] Growth & Ads Alert` if a tripwire fired; `Monday Growth & Agency Review` on Mondays). Otherwise, output the concise markdown summary directly in chat.
