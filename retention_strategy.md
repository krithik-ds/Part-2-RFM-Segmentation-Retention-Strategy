# Retention Strategy — D2C Churn Capstone (Part 2)

**Author:** Data Analytics Team  
**Snapshot Date:** 2025-09-30  
**Total Customers Segmented:** 2,400

---

## Segmentation Overview

Six segments were created by combining RFM scores (Recency, Frequency, Monetary — each scored 1–4 on 180-day window) with two additional signals: support ticket volume (90-day window) and web/app session activity (30-day window).

| Segment | Count | Churn Rate | Avg Recency | Avg Freq (180d) | Avg Spend (180d) | Avg Sessions |
|---|---:|---:|---:|---:|---:|---:|
| Champions | 313 | **5%** | 11 days | 2.9 orders | ₹2,186 | 7.8 |
| Loyal Customers | 460 | 24% | 39 days | 2.4 orders | ₹1,709 | 6.4 |
| New / Low Engagement | 377 | 27% | 32 days | 1.0 orders | ₹769 | 6.1 |
| At-Risk | 440 | 56% | 93 days | 1.8 orders | ₹1,396 | 5.4 |
| Discount Sensitive | 266 | 62% | 86 days | 1.3 orders | ₹830 | 5.2 |
| Dormant | 544 | **90%** | 206 days | 0.6 orders | ₹452 | 3.0 |

---

## Segment Definitions & Justification

### 1. Champions (R=4, F≥3, M≥3)
Customers with the most recent orders, highest purchase frequency, and highest spend in the last 180 days. These are the brand's most valuable customers — the goal is to keep them delighted, not to discount them.

### 2. Loyal Customers (R≥3, F≥3)
Consistent buyers who purchase regularly and have visited recently. Their 24% churn rate shows they are not completely safe — some are at risk of falling to "At-Risk" next quarter.

### 3. New / Low Engagement (R≥3, F<2, low avg discount)
Customers who joined recently or made only one purchase but are still visiting. The window to convert them into loyal customers is open — but narrow.

### 4. At-Risk (R=2, F≥2 or M≥2, avg discount <35%)
Previously decent buyers who have gone quiet. Recency score of 2 means they haven't ordered in roughly 65–130 days. Their spend history suggests they can be won back if contacted now.

### 5. Discount Sensitive (F≥2, avg discount ≥35%)
Customers who buy only when a significant discount is applied. Their 62% churn rate reflects what happens when the offer stops. Continuing to discount them may extend their LTV marginally, but risks training a discount expectation.

### 6. Dormant (R=1)
Last order more than ~130 days ago. A 90% churn rate means most of these customers are effectively lost. Reactivation cost must be weighed carefully against the very low expected return.

---

## Retention Actions by Segment

### Champions — Protect & Reward
**Goal:** Prevent churn before it even appears. These 313 customers are responsible for a disproportionate share of revenue.

- Invite to exclusive loyalty programme upgrade (Gold → Platinum)
- Early access to new product launches in their preferred category
- Personalised replenishment reminders (e.g., "Your skin-care routine is due for a refresh")
- A handwritten thank-you note or premium packaging on next order
- **No discount needed** — discounting Champions trains them to expect it

**Campaign type:** Value-add (non-monetary)  
**Estimated cost per customer:** ₹0–₹15 (loyalty point top-up)

---

### Loyal Customers — Strengthen the Relationship
**Goal:** Prevent drift into At-Risk territory. The 24% churn rate is manageable but worth addressing proactively.

- Loyalty programme enrolment for those not yet enrolled (57% of this segment)
- Category cross-sell: "You love Skin Care — try our new Wellness range"
- A milestone reward at their next purchase (e.g., 5th order gets free shipping)
- Soft nudge email if no session in 10 days

**Campaign type:** Loyalty + light personalisation  
**Estimated cost per customer:** ₹10–₹20

---

### New / Low Engagement — Convert the First-Timers
**Goal:** Turn a one-time buyer into a habitual customer. The 27% churn rate is deceptive — many of these customers simply haven't had the chance to buy again yet.

- Post-first-purchase onboarding sequence (usage tips, review request, complementary product suggestions)
- Free shipping on second order within 30 days
- Skin-type quiz / personalisation prompt to build a product profile
- Loyalty programme sign-up nudge

**Campaign type:** Onboarding & education  
**Estimated cost per customer:** ₹8–₹15

---

### At-Risk — Act Now Before They Become Dormant
**Goal:** This is the highest-priority re-engagement segment. A 56% churn rate with a moderate purchase history means these customers had a reason to buy — something broke the habit.

- Personalised win-back email: "We miss you — here's what's new in [preferred category]"
- A time-limited moderate offer (15–20% off, not a blanket dump discount)
- If they have a support ticket in the last 90 days, add a personal apology note
- SMS nudge for those with marketing consent

**Campaign type:** Win-back with moderate incentive  
**Estimated cost per customer:** ₹20–₹35

---

### Discount Sensitive — Wean Off Discounts, Build Value
**Goal:** Retain revenue without permanently anchoring these customers to steep discounts. Their 62% churn rate partly reflects that they bought only when discounts ran.

- Do **not** send another bulk discount immediately — test a value message first
- Offer loyalty point accumulation ("earn points, not just discounts")
- Bundle offer: combine 2 products they've bought separately at a slight saving, framed as convenience not a sale
- If re-engagement fails in 30 days, offer a one-time moderate discount as a last resort

**Campaign type:** Value messaging → conditional discount  
**Estimated cost per customer:** ₹12–₹25

---

### Dormant — Selective Reactivation Only
**Goal:** Recover the small fraction who may still be reachable. Do not spend budget uniformly on 544 customers with 90% churn probability.

- Short, low-cost "we've changed" email — highlight new products or formulations
- For those who had a support complaint: acknowledge it explicitly
- Set a strict response threshold: if no click/visit within 14 days of reactivation email, suppress from further spend
- Budget only for the top 100 dormant customers by historical spend

**Campaign type:** Low-cost reactivation with quick kill-switch  
**Estimated cost per customer:** ₹5–₹10

---

## Campaign Budget Prioritisation

**Assumed budget: ₹50,000**

The goal is to maximise expected retained revenue per rupee spent. The priority order below reflects churn severity, reachability, and expected revenue recovery.

| Priority | Segment | Customers Targeted | Budget Allocation | Rationale |
|---|---|---:|---:|---|
| 1 | At-Risk | 440 | ₹14,000 | High churn rate, meaningful spend history, still reachable |
| 2 | Dormant (top 100 by spend) | 100 | ₹800 | Selective only — most are unrecoverable |
| 3 | Loyal Customers | 460 | ₹9,000 | Proactive insurance — cheap to retain before they slip |
| 4 | Discount Sensitive | 266 | ₹5,300 | Value messaging first; minimal discount spend |
| 5 | New / Low Engagement | 377 | ₹4,500 | Onboarding costs are low; conversion payoff is high |
| 6 | Champions | 313 | ₹4,500 | Non-monetary perks; essential not to ignore them |
| **Reserve** | — | — | ₹11,900 | For A/B tests and unexpected wins |

**Why At-Risk is Priority #1:**  
The 440 At-Risk customers have an average 180-day spend of ₹1,396. Even recovering 25% of them (110 customers) at an average re-purchase of ₹1,000 generates ₹110,000 in revenue — a 7.8× return on the ₹14,000 allocation.

**Why Champions are last despite being most valuable:**  
They have only a 5% churn rate and don't need a financial incentive. Spending heavily on them would be wasted money and risks eroding the premium perception of the brand.

---

## Non-RFM Signals Used

### Signal 1: Support Ticket Volume (90-day)
Customers with ≥2 support tickets in the last 90 days were flagged as higher priority within their segment. A support complaint, especially one with negative sentiment, significantly increases the chance of churn if not addressed. This signal is used to escalate the intervention type (e.g., an At-Risk customer with 3 tickets gets a personal outreach, not just an email).

### Signal 2: Web/App Sessions (30-day)
Session count in the last 30 days acts as a real-time engagement signal layered on top of RFM. A Loyal Customer with zero sessions in September is treated as higher priority than one with 8 sessions, even if their RFM scores are identical. Similarly, a Dormant customer with 5+ sessions in the last 30 days suggests some residual interest and is bumped up in the reactivation shortlist.

---

*Segment assignment logic and all metrics computed on pre-snapshot data only (order_date ≤ 2025-09-30).*
