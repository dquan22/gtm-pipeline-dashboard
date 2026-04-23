# GTM Pipeline Dashboard — Google Sheets

A sales pipeline management dashboard built entirely in Google Sheets, designed to give a sales manager a real-time view of deal health, rep performance, and revenue risk across a 19-deal B2B pipeline. Built as a RevOps portfolio project demonstrating spreadsheet modeling, formula design, and operational insight generation without external BI tooling.

---

## What the Dashboard Does

The dashboard transforms a flat deal export (one row per deal) into four purpose-built views that surface the information a manager needs to run a pipeline review: where deals are stacking up by stage, which reps are carrying risk, which deals are going cold, and how activity maps to outcomes over time.

All date-dependent metrics — days since last activity, days until close, stale deal flags — recalculate live using `TODAY()`, so the dashboard reflects the current state of the pipeline without manual updates.

**Dataset:** 19 deals across 5 pipeline stages (Prospecting → Discovery → Demo → Proposal → Negotiation → Closed Won/Lost), owned by three reps: Sarah, Marcus, and Priya.

---

## The Four Tabs

### 1. Raw Data

The source-of-truth table. Each row is a deal with the following fields:

| Column | Description |
|---|---|
| Deal Name | Unique identifier |
| Company | Account name |
| Owner | Rep (Sarah, Marcus, Priya) |
| Stage | Current pipeline stage |
| Deal Value ($) | Expected contract value |
| Created Date | When the deal was opened |
| Expected Close Date | Target close date |
| Last Activity Date | Most recent logged touchpoint |
| Days in Current Stage | How long the deal has been at its current stage |
| Days Since Last Activity | Calculated from `Last Activity Date` — flags stale deals |

Conditional formatting on this tab highlights deals at risk: rows where `Days Since Last Activity > 14` turn amber; rows exceeding 30 days turn red. This makes neglected deals immediately visible during a scroll without needing a separate report.

**Key formula — Days Since Last Activity:**
```
=TODAY() - H2
```
Subtracting a date from `TODAY()` returns an integer count of days. Because this recalculates on every sheet open, it never goes stale.

**Key formula — overdue close date flag (used in conditional formatting):**
```
=AND(G2<>"", G2<TODAY())
```
Highlights any deal whose expected close date has already passed without reaching Closed Won/Lost — a common signal of a deal in trouble that hasn't been formally updated.

---

### 2. Pipeline Summary

An aggregate view of the pipeline broken out by stage. Each stage row shows deal count, total value, and average deal size. A secondary breakdown shows the same metrics by rep.

**Key formula — deal count by stage:**
```
=COUNTIFS(Raw_Data!D:D, A2)
```
`COUNTIFS` counts rows in the Stage column that match the stage label in the summary table. Adding a second criteria range/pair extends it to cross-filter by rep and stage simultaneously:
```
=COUNTIFS(Raw_Data!D:D, $A2, Raw_Data!C:C, B$1)
```
This two-axis version drives the rep × stage matrix, letting you see that Marcus has two deals in Discovery but one of them (Ironclad Defense, $92K) has been in-stage for 99 days — a red flag a single-dimension count would hide.

**Key formula — pipeline value by stage:**
```
=SUMIFS(Raw_Data!E:E, Raw_Data!D:D, A2)
```
`SUMIFS` mirrors the `COUNTIFS` logic but sums Deal Value instead of counting rows. The same two-axis pattern applies for the rep breakdown.

**Key formula — weighted pipeline value (probability-adjusted):**
```
=SUMIFS(Raw_Data!E:E, Raw_Data!D:D, "Negotiation") * 0.80
  + SUMIFS(Raw_Data!E:E, Raw_Data!D:D, "Proposal") * 0.50
  + SUMIFS(Raw_Data!E:E, Raw_Data!D:D, "Demo") * 0.30
  + SUMIFS(Raw_Data!E:E, Raw_Data!D:D, "Discovery") * 0.15
  + SUMIFS(Raw_Data!E:E, Raw_Data!D:D, "Prospecting") * 0.05
```
Applies standard stage-based win probabilities to produce a probability-weighted forecast — the number a manager would report up to leadership rather than the raw pipeline total.

---

### 3. Rep Performance & Risk

A per-rep scorecard combining volume, value, and risk signals in one view.

Metrics per rep:
- Total deals owned
- Total pipeline value
- Deals closing within 30 days (urgency signal)
- Deals with no activity in the last 14 days (neglect signal)
- Average days in current stage (velocity signal)

**Key formula — deals closing within 30 days:**
```
=COUNTIFS(Raw_Data!C:C, A2, Raw_Data!G:G, "<="&(TODAY()+30), Raw_Data!G:G, ">"&TODAY(), Raw_Data!D:D, "<>Closed Won", Raw_Data!D:D, "<>Closed Lost")
```
Chains four criteria in one `COUNTIFS`: matching rep, close date within the next 30-day window, and excluding already-closed deals. This is the formula pattern that makes `COUNTIFS` genuinely powerful — arbitrary AND logic across columns without helper columns or array formulas.

**Key formula — stale deals per rep:**
```
=COUNTIFS(Raw_Data!C:C, A2, Raw_Data!J:J, ">"&14)
```
Counts deals owned by the rep where Days Since Last Activity exceeds 14. Used to flag reps who may be underworking part of their book.

Conditional formatting on this tab colors the stale-deal count: green for 0, amber for 1, red for 2+. This turns the table into a quick visual health check — if a rep's row is predominantly red, the pipeline review conversation starts there.

---

### 4. Activity Heatmap

A calendar-style heatmap showing deal activity density by week, used to spot patterns in when deals are being worked and identify dry spells.

Rows are weeks; columns are individual reps (plus a total column). Each cell contains a count of deals where `Last Activity Date` falls within that week's Monday–Sunday window.

**Key formula — activity count for a given rep and week:**
```
=COUNTIFS(Raw_Data!C:C, B$1, Raw_Data!H:H, ">="&$A2, Raw_Data!H:H, "<"&($A2+7))
```
`$A2` is the Monday of the target week. Adding 7 gives the following Monday, creating a half-open interval that correctly bins each date into exactly one week without double-counting.

Conditional formatting uses a color scale (white → blue) mapped to the count range. Higher activity density produces darker cells, making it immediately visible which weeks each rep was actively working deals and which weeks were quiet.

---

## Insights the Dashboard Is Designed to Surface

These are the questions the dashboard is built to answer in a weekly pipeline review:

**1. Where is revenue at risk?**
The Rep Performance tab flags Marcus's Ironclad Defense deal ($92K, 99 days in Discovery, 92 days since last activity) as a high-value deal in serious jeopardy. A raw pipeline total wouldn't surface this.

**2. What is the realistic forecast vs. the nominal pipeline?**
Raw open pipeline of ~$736K becomes a probability-weighted forecast of roughly $330K once stage-based win rates are applied — a material difference when setting expectations with leadership.

**3. Which deals are about to expire?**
Atlas Global Shipping ($88K) and Cascade Law Partners ($41K) both show Proposal-stage deals with close dates at or past the current date — deals that need an immediate decision or stage update.

**4. Are reps working their full books evenly?**
The heatmap makes it visible if a rep's activity clusters into a few weeks rather than sustained cadence — a signal of reactive rather than proactive pipeline management.

**5. Where is the pipeline thin?**
With only two deals in Negotiation and the Closed Won total at two deals for $80K, the dashboard makes it clear that future-quarter pipeline coverage in early stages is the constraint to address now.

---

## Adapting for a Different Dataset

The dashboard is built to be template-portable. To use it with a different data export:

**1. Replace the Raw Data tab.** Paste your deal export starting at row 2 with headers in row 1. The column order must match, or named ranges / column references in formulas need to be updated.

**2. Update stage labels.** The Pipeline Summary and Rep Performance tabs reference stage names as string literals (e.g., `"Discovery"`, `"Proposal"`). If your CRM uses different stage names, do a find-and-replace across both tabs.

**3. Adjust win probabilities.** The weighted forecast in Pipeline Summary uses assumed stage probabilities. Replace the multipliers in the weighted pipeline formula with your organization's historical win rates by stage. If you have this data in a lookup table, convert the formula to use `VLOOKUP` or `INDEX/MATCH` against that table so probabilities update in one place.

**4. Update rep names.** The Rep Performance tab uses rep names as criteria in `COUNTIFS` and `SUMIFS`. If your data uses IDs rather than names, add a lookup column to Raw Data that maps IDs to display names, then reference that column in the summary formulas.

**5. Adjust the stale-activity threshold.** The 14-day and 30-day thresholds used in conditional formatting and `COUNTIFS` formulas are business-logic decisions. Change these constants directly in the formulas, or replace them with a reference to a configuration cell (e.g., `Settings!B2`) so they can be adjusted without editing formulas.

**6. Extend the heatmap date range.** The Activity Heatmap generates week rows from a start date in column A using `=A2+7` to increment. Add or remove rows to expand or contract the time window. The `COUNTIFS` formula is parameterized by the date in column A, so it extends automatically.

---

## File Structure

```
gtm-pipeline-dashboard/
├── deals.csv                    # Source dataset (19 deals, 10 fields)
├── Pipeline Summary.png         # Screenshot: stage and rep aggregate view
├── Raw Data.png                 # Screenshot: source table with conditional formatting
├── Rep deal count by stage.png  # Screenshot: rep × stage count matrix
├── Rep deal value by stage.png  # Screenshot: rep × stage value matrix
├── Rep performance and risk.png # Screenshot: per-rep scorecard with risk flags
├── Activity Heatmap.png         # Screenshot: weekly activity heatmap
└── README.md
```

---

## Stack & Skills Demonstrated

| Area | Detail |
|---|---|
| **Spreadsheet modeling** | Multi-tab architecture with a single source-of-truth data layer |
| **Formula design** | `COUNTIFS`, `SUMIFS`, `TODAY()`, `AND()`, date arithmetic, multi-criteria chaining |
| **Conditional formatting** | Rule-based color coding for risk flagging; color scale for heatmap density |
| **RevOps thinking** | Probability-weighted forecasting, stale-deal detection, velocity analysis |
| **Dashboard UX** | Layered views from raw data → aggregate → rep scorecard → activity pattern |

The dashboard was built without Apps Script, external add-ons, or pivot tables — deliberately, to demonstrate that formula-layer logic can carry significant analytical weight when structured well.
