# Part 2 — RFM Segmentation & Retention Strategy

Capstone: D2C Customer Churn Intelligence & Retention API

---

## What's in this repo

```
├── rfm_segmentation.ipynb     # Main notebook: RFM build → scoring → segmentation → charts
├── segments.csv               # Output: 2,400 customers with segment labels and features
├── retention_strategy.md      # Segment-by-segment retention actions + budget prioritisation
├── manual_review_cases.md     # 10 specific customers with conflicting signals and decisions
├── requirements.txt           # Python dependencies
├── data/                      # Place the 7 CSV files here (see below)
└── charts/                    # Auto-generated charts (7 files)
```

---

## Setup

```bash
pip install -r requirements.txt
```

---

## Data

Place all 7 raw CSV files in the `data/` folder:

```
data/customers.csv
data/orders.csv
data/support_tickets.csv
data/web_events_snapshot.csv
data/churn_labels.csv
data/rfm_modeling_snapshot.csv
data/intervention_history.csv
```

---

## Run the notebook

```bash
jupyter notebook rfm_segmentation.ipynb
```

Run all cells top to bottom. Charts will be saved to `charts/` automatically.

---

## Segment Summary

| Segment | Count | Churn Rate | Priority |
|---|---:|---:|---|
| Champions | 313 | 5% | Protect — non-monetary perks |
| Loyal Customers | 460 | 24% | Strengthen — loyalty + cross-sell |
| New / Low Engagement | 377 | 27% | Convert — onboarding sequence |
| At-Risk | 440 | 56% | **Win back — highest ROI** |
| Discount Sensitive | 266 | 62% | Value messaging over discounts |
| Dormant | 544 | 90% | Selective reactivation only |

---

## RFM Design Decisions

- **Recency:** Full order history (not windowed) — captures how recently any purchase occurred
- **Frequency & Monetary:** 180-day window — avoids penalising newer customers
- **Scoring:** Quartile-based (1–4), combined into RFM total (3–12)
- **Additional signals:** Support ticket volume/sentiment (90d) and web sessions (30d) used to refine within-segment prioritisation

---

## Budget Allocation (₹50,000)

At-Risk customers are Priority #1. Recovering 25% of the 440 At-Risk customers (avg spend ₹1,396) generates ~₹110,000 revenue — 7.8× return on the ₹14,000 allocation. See `retention_strategy.md` for full breakdown.
