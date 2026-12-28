# Results — Balance Sheet Reconciliation Tracker

> SAMPLE / SYNTHETIC DATA — computed by running the code on the
> invented dataset in `data/sample_data.csv`. Not real company results.

## Headline metrics

- **Items reconciled:** 60
- **Matched items:** 51
- **Match rate %:** 85.0
- **Breaks to investigate:** 9
- **Net difference (AED):** -6272.88
- **Gross break value (AED):** 29904.08
- **Largest single break (AED):** 7617.54
- **Breaks older than 30 days:** 4
- **Total gl_balance_aed (AED):** 5040490.28
- **Total subledger_balance_aed (AED):** 5046763.16

## Interpretation

- Match rate 85.0%; 9 break(s) worth AED 29,904 gross need clearing.
- Ageing rule: breaks older than 30 days are escalated — old reconciling items are where errors hide.
- Tolerance: differences up to AED 0.01 treated as matched (rounding only).

Full detail: `outputs/summary.csv`.
