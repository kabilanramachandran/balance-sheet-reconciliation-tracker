# Balance Sheet Reconciliation Tracker

**GL-vs-subledger reconciliation status with gross break value and ageing for sign-off.**

By **Kabilan Ramachandran** — FP&A Analyst / Senior Accountant · MSc Business Analysis · CIMA in progress (Management Case Study level) · 7+ years UAE & Sri Lanka finance
Category: Month-End Close & Consolidation · Tools: Python, pandas

![Balance Sheet Reconciliation Tracker — dashboard summary from sample data](outputs/dashboard.png)
*Dashboard computed from this project's synthetic sample data by running the code — KPI cards, chart and detail view. Not real company results.*

![Balance Sheet Reconciliation Tracker — chart from sample data](outputs/chart.png)
*Chart computed from this project's synthetic sample data by running the code — not real company results.*

## Key numbers from the sample run

| Metric | Sample value |
|---|---:|
| Items reconciled | 60 |
| Matched items | 51 |
| Match rate % | 85.00% |
| Breaks to investigate | 9 |
| Net difference (AED) | -6,272.88 |
| Gross break value (AED) | 29,904 |

> **Insight:** Match rate 85.0%; 9 break(s) worth AED 29,904 gross need clearing.

## The problem it solves
Balance-sheet accounts are signed off without evidence that GL and subledger actually agree.

## Approach
1. Match two sources line by line within a rounding tolerance.
2. Age and value the breaks.
3. Escalate breaks older than 30 days.

## Skills on show — hire me for
This project demonstrates balance-sheet reconciliation discipline — and close checklists that escalate overdue items by owner. The method transfers directly to live ERP/reporting data; the sample dataset is only there so you can verify the logic yourself.

Available for freelance/consulting engagements in this area: **[https://kabilanramachandran.github.io/](https://kabilanramachandran.github.io/)**

## Run it yourself
```bash
pip install -r requirements.txt
python balance_sheet_reconciliation_tracker.py
```
Outputs are written to `outputs/results.md` and `outputs/summary.csv`.
The committed outputs were produced by actually running this code on the
sample dataset — re-running reproduces them exactly (deterministic data).

## Sample data & honesty note
> **Sample / synthetic portfolio project.** `data/sample_data.csv` (60 rows) is invented and labelled in `data/SAMPLE-DATA-NOTICE.txt`; every number above was produced by actually running this code on that dataset. No real clients, employers or results are claimed. Amounts are in AED where stated, reflecting a UAE finance context.

## Files
- `balance_sheet_reconciliation_tracker.py` — analysis code (runnable)
- `data/sample_data.csv` — synthetic sample dataset
- `outputs/results.md` — computed headline metrics and interpretation
- `outputs/summary.csv` — full computed detail
- `outputs/chart.png` — chart rendered from the computed sample outputs

## Skills shown
Month-end close, Reconciliations, Consolidation, IFRS awareness · Python, pandas

## Limitations
Rules and rates here are documented sample inputs, not your company's policy. Nothing in this repo is tax, audit or investment advice.

---
Related projects: [month-end-close-checklist-automation](https://github.com/kabilanramachandran/month-end-close-checklist-automation) · [bank-reconciliation-automation](https://github.com/kabilanramachandran/bank-reconciliation-automation)
