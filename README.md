# AI Growth Operator & Daily Watchdog Kit

> **What this is:** A playbook, prompt, and experiment workflow kit — **not** a standalone codebase. Your AI coding agent (Antigravity / Gemini, Claude Code, Codex, etc.) runs the daily checks and generates any platform scripts you need.

## Fastest Setup (Copy-Paste Into Gemini / Antigravity or Claude Code)

Unzip this folder into your project (or drop it anywhere locally) and paste this prompt into your AI coding agent:

```text
Read growth-operator-kit/README.md and set up this AI Growth Operator & Daily Watchdog kit for my repo:
1. Ask me for my Google Ads Customer ID, target Brand & Non-Brand CPA, protected landing page URLs, timezone, and email address (and whether I'm using Gemini/Antigravity or Claude Code).
2. Install SKILL.md, experiments-log-template.md, and daily-prompt.md into the right paths for my tool with all placeholders filled in.
3. Check which MCP servers I already have connected (Google Ads, PostHog, Stripe, Search Console, Gmail) and tell me any missing ones to connect.
4. Set up the 8:30 AM daily schedule (without enabling live ad mutations — keep it read-only on ads and site files) and run one test dry-run so I can see my first attribution table.
```

---

A **read-only-by-default, human-in-the-loop** growth system for bootstrapped founders and small teams. It replaces scattered dashboards with **one 8:30 AM daily digest** that reconciles Paid Search, SEO, and AI Search (ChatGPT / Perplexity) back to real first-party orders — while catching silent ad-platform leaks before they burn cash.

---

## Core Philosophy

1. **Read-only on live ads and website files:** The daily watchdog never mutates bids, budgets, keywords, or site HTML on its own. (It only writes to your local experiments log and the daily HTML digest.)
2. **First-party truth > ad-platform UI:** Measure real CPA from Stripe / PostHog / your database, never blindly from GA4 or platform-reported ROAS.
3. **Engineering-grade safety on every approved change:** Every live change requires your explicit sign-off, a dry-run / `validateOnly` preflight, a `<= 20%` step cap, a rollback snapshot, and **live read-back verification** (catching silent API failures like Microsoft Ads returning `200 OK` while leaving Audience Network enabled).
4. **One plain morning table:** All 8 channels (Google Ads, Microsoft Ads, Paid Social, AI Search, Organic Search, Partners, Email & SMS, Direct) sum cleanly to **100% of real orders** with zero double-counting. See [`sample-morning-email.md`](./sample-morning-email.md) for an example.

---

## How My Own Setup Is Wired (If You Want to Copy It)

If you want to replicate the exact stack I run every morning at 8:30 AM:

1. **Agent & Schedule:** Runs on Antigravity / Gemini via a scheduled `sidecar.json` (8:30 AM daily, read-only on ads and site files). If you use Claude Code, run the exact same [`daily-prompt.md`](./daily-prompt.md) via `crontab`.
2. **Revenue, Clicks & SEO in One Place:** Stripe, Postgres, and Google Search Console all sync into **PostHog Data Warehouse**, so one `posthog` MCP server answers real Stripe orders, click IDs/UTMs, ChatGPT referrals, and Search Console rankings in a single SQL query.
3. **Google Ads:** Official open-source [Google Ads MCP](https://github.com/googleads/google-ads-mcp) for read-only daily checks. Any approved bid/ad change runs through a small local script with `validateOnly` preflight, rollback snapshot, and live read-back verification.
4. **Microsoft Ads:** A small local read-only REST v13 Node script that checks yesterday + 7d/30d spend, disapproved ads, geo-lock, and Audience Network settings.
5. **Code Releases & SEO Guardrails:** Local `git log` (so Monday's review ties conversion drops directly to recent deploys) + a lightweight local script checking `sitemap.xml`, `llms.txt`, `robots.txt` AI-bot access, and JSON-LD validity.
6. **Morning Email:** Writes a clean inline-CSS HTML digest to `/tmp/daily-growth-pulse.html` and sends it via a tiny Node email script (Resend/SMTP). Without a mailer, it saves the HTML and prints the digest in chat.

---

## Data Sources & Wiring (How Everything Connects)

| Source | How It Connects | Notes |
|---|---|---|
| **Google Ads** | Official open-source [Google Ads MCP Server](https://github.com/googleads/google-ads-mcp) | Provides `customers_list_accessible_customers` and `search_search` (read-only GAQL). |
| **Stripe + Search Console + Events** | **PostHog MCP** (recommended — sync Stripe, Postgres & Google Search Console into PostHog Data Warehouse so one SQL query reads all three) | Or connect separate Stripe MCP + GSC MCP servers if you don't use PostHog. |
| **Microsoft Ads** | Optional small read-only REST v13 script (Node/Python) | Microsoft does not ship an official CLI; ask your agent to generate a read-only REST v13 audit script (campaigns, reports, editorial status) and grant it in your agent's permissions. |
| **Git Releases** | Local `git log` | Lets the Monday review tie conversion-rate shifts directly to recent deploys. |
| **Email Delivery** | Optional mailer script (Resend / Postmark / SMTP) or Gmail MCP | If you don't wire an email sender, the prompt outputs the digest directly in your agent chat and saves it to `/tmp/daily-growth-pulse.html`. |

> **Important Attribution Note (Read Before Tier 2/3):** Stripe alone does **not** store `gclid`, `msclkid`, `utm_source`, `utm_medium`, or referring domain (`chatgpt.com`). To populate the 8-channel Attribution Table accurately instead of seeing everything under `Direct / Other`, capture click IDs, UTMs, and first-touch referrer on landing and pass them into your Stripe Checkout `metadata` (or join Stripe checkout session IDs to PostHog `Order Completed` events).

---

## 3-Tier Onboarding (Start Small, Layer Over Time)

| Tier | What You Connect | Setup Time | What You Unlock |
|---|---|---:|---|
| **Tier 1 (Watchdog)** | Google Ads MCP (+ optional Microsoft Ads script) | ~10 min | Daily spend/CPC/budget tripwires, Auto-Apply hijack detection, geo-lock leaks, disapproved ads, N-gram waste |
| **Tier 2 (Revenue + SEO)** | + Stripe & GSC (via PostHog Warehouse or MCPs) | ~30 min | Real first-party CPA vs platform UI, striking-distance SEO queries (pos 4–12), human-approved 28-day SEO tests |
| **Tier 3 (Full Attribution + OCI)** | + First-touch UTM/click-ID capture + Server OCI | ~1–2 hrs | Full 8-channel Attribution Table (incl. ChatGPT / AI Search orders & annual share) + server-side net-margin offline conversions |

---

## Setup for Gemini / Antigravity

1. Copy [`SKILL.md`](./SKILL.md) into your repo at `.agents/skills/growth-operator/SKILL.md` and fill in your `<YOUR_...>` targets and protected URLs.
2. Copy [`experiments-log-template.md`](./experiments-log-template.md) into `docs/growth-experiments-log.md`.
3. Copy [`daily-prompt.md`](./daily-prompt.md) into `docs/daily-growth-prompt.md` and replace the `<YOUR_...>` placeholders.
4. Connect the [Google Ads MCP](https://github.com/googleads/google-ads-mcp) and PostHog MCP (with Stripe + GSC synced into PostHog Data Warehouse, or add your own Stripe/GSC MCPs).
5. Copy [`daily-growth-pulse.sidecar.json`](./daily-growth-pulse.sidecar.json) into `~/.gemini/config/sidecars/daily-growth-pulse/sidecar.json`, update `<YOUR_REPO_PATH>`, `<YOUR_GADS_CUSTOMER_ID>`, and `<YOUR_EMAIL>`, and add any optional `access_grants` for your mailer script or Microsoft Ads script.
6. Run one interactive test run first to verify permissions before enabling the schedule in the Automations dashboard.

---

## Setup for Claude Code (or Any Cron + CLI Agent)

1. Copy [`SKILL.md`](./SKILL.md) into `.claude/skills/growth-operator/SKILL.md` (or reference it from `CLAUDE.md`) and fill in your `<YOUR_...>` targets.
2. Copy [`experiments-log-template.md`](./experiments-log-template.md) into `docs/growth-experiments-log.md`.
3. Copy [`daily-prompt.md`](./daily-prompt.md) into `docs/daily-growth-prompt.md` and replace the `<YOUR_...>` placeholders.
4. Add the [Google Ads MCP](https://github.com/googleads/google-ads-mcp) and PostHog MCP (or Stripe + GSC MCPs) to your Claude Code MCP config (`.mcp.json` or `~/.claude.json`).
5. **Run on demand** inside Claude Code:
   ```text
   Follow docs/daily-growth-prompt.md
   ```
6. **Or schedule it daily at 8:30 AM** via `crontab -e` (replace `/path/to/claude` with the output of `which claude`, since `cron` uses a minimal `PATH`):
   ```cron
   30 8 * * * cd /path/to/your/repo && /path/to/claude -p "$(cat docs/daily-growth-prompt.md)" --allowedTools "mcp__google-ads__*,mcp__posthog__*,Read,Write(docs/growth-experiments-log.md),Write(/tmp/daily-growth-pulse.html),Bash(git log:*)" >> ~/growth-pulse.log 2>&1
   ```
   - *MCP server names:* `mcp__google-ads__*` and `mcp__posthog__*` assume you named those servers `google-ads` and `posthog` in your MCP config; adjust if yours differ.
   - *Write safety:* Scoping `Write(...)` to the experiments log and `/tmp/daily-growth-pulse.html` prevents unattended runs from editing site files.
   - *Email under cron:* Because cron has no interactive chat, either add your mailer script / Gmail MCP tool to `--allowedTools` or read `/tmp/daily-growth-pulse.html` and `~/growth-pulse.log`.

---

## Files Included

- [`README.md`](./README.md) — This guide (Gemini/Antigravity + Claude Code setup).
- [`SKILL.md`](./SKILL.md) — The AI Growth Operator playbook & safety rules.
- [`daily-prompt.md`](./daily-prompt.md) — Tool-agnostic daily & Monday review prompt (works in Gemini, Claude Code, Codex, or cron).
- [`daily-growth-pulse.sidecar.json`](./daily-growth-pulse.sidecar.json) — Antigravity / Gemini scheduled automation config template.
- [`experiments-log-template.md`](./experiments-log-template.md) — Ads (`EXP-XX`, +14d) & SEO (`SEO-EXP-XX`, +14d/+28d) ledger.
- [`sample-morning-email.md`](./sample-morning-email.md) — Realistic example of the 8:30 AM digest (fake company & numbers).

---

**License:** MIT — use, adapt, and share freely.

---

*Built while bootstrapping [SecondSim](https://www.secondsim.co.uk) (a second UK 07 mobile number on eSIM for freelancers and small teams).*
