# Growth Experiments Log (Human-in-the-Loop)

Every approved Paid Ads (`EXP-XX`) or SEO (`SEO-EXP-XX`) change is logged here before shipping and graded on its Grade Date during the Monday review.

---

## Paid Ads Experiments (`+14d` Grade Date)

- **Rules:** Max `20%` step change per cycle, `7–14d` learning-phase freeze, `validateOnly` preflight + rollback snapshot + read-back verification required.

| ID | Shipped | Platform & Entity | Change | Hypothesis & Pass Criteria | Grade Date (+14d) | Status / Grade | Rollback Path |
|---|---|---|---|---|---|---|---|
| `EXP-01` | YYYY-MM-DD | Google Ads — Brand | Example: Pause Auto-Apply & cap Max CPC | Example: Brand CPC <= £0.50, True CPA < £3 | YYYY-MM-DD | `ACTIVE` | `revert script / snapshot` |

---

## SEO & AI-Search Experiments (`+14d` Guardrail / `+28d` Formal Grade)

- **Rules:** Hard read-only automation (zero autonomous edits or IndexNow pings). Max 1 active test per URL, max 2–3 concurrent sitewide. Compare settled 28d post vs 28d pre against 1–2 untouched matched control pages via Difference-in-Differences: `(Test_Post / Test_Pre) - (Control_Post / Control_Pre)`.

### Pending Human Approval

| ID | Proposed | Target URL & File | Change Type | CRO-Protected? | Hypothesis & Primary KPI | Matched Control | Status |
|---|---|---|---|---|---|---|---|
| `SEO-EXP-01` | YYYY-MM-DD | `/example-page` | Title / Meta / Internal Links | No | Lift UK GSC CTR from 2% → 4% | `/control-page` | `AWAITING APPROVAL` |

### Active & Completed SEO Experiments

| ID | Shipped | Commit | Target URL | Change Summary | Matched Control | Pre-28d Baseline (GSC / CVR) | +14d Guardrail | +28d Grade Date (≥ T+31d) | Verdict | Notes / Action |
|---|---|---|---|---|---|---|---|---|---|---|
| *(none yet)* | — | — | — | — | — | — | — | — | — | — |
