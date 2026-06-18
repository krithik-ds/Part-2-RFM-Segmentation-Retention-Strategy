# Manual Review Cases — D2C Churn Capstone (Part 2)

**Purpose:** These 10 customer cases illustrate situations where the automated RFM segment assignment alone is not sufficient to decide the right retention action. Each case presents conflicting signals that require human judgment.

---

## Case 1 — CUST00036: Loyal on Paper, Churning in Reality

**Segment:** Loyal Customers | **Actual churn:** Yes (churned)

| Signal | Value |
|---|---|
| Recency | 27 days |
| Frequency (180d) | 4 orders |
| Monetary (180d) | ₹1,737 |
| Avg discount | 36% |
| Sessions (30d) | 0 |
| Support tickets (90d) | 1 (100% negative sentiment) |
| Return rate | 25% |
| Loyalty tier | Silver |

**The conflict:** CUST00036 qualifies as Loyal — recent order 27 days ago, 4 purchases in 180 days. But three signals are flashing red simultaneously: (1) zero web sessions in September despite ordering in early September, (2) their only support ticket in 90 days was 100% negative sentiment, and (3) their last order was returned with a 1-star rating.

**Decision:** Do not treat this as a normal Loyal Customer. This customer is an "angry loyalist" — they may have just churned with their last order as the final straw. Recommended action: personal outreach from a customer service manager (not a marketing email), acknowledging the product return and offering a replacement or full credit. Skip any automated discount campaign for now.

---

## Case 2 — CUST00026: At-Risk Score, But Actively Browsing

**Segment:** At-Risk | **Actual churn:** No (did not churn)

| Signal | Value |
|---|---|
| Recency | 72 days |
| Frequency (180d) | 3 orders |
| Monetary (180d) | ₹3,561 |
| Avg discount | 16% |
| Sessions (30d) | 14 |
| Last visit | 26 days ago |
| Support tickets (90d) | 1 (negative) |
| Loyalty tier | Not Enrolled |

**The conflict:** The 72-day recency pushes this customer into At-Risk by RFM logic. But 14 sessions in the last 30 days is extremely high engagement — more than most Champions. The customer is clearly window-shopping but hasn't converted. Their spend when they do buy is high (₹1,186 avg per order) and they don't rely on discounts.

**Decision:** This is a high-intent browser who needs a conversion nudge, not a win-back campaign. A "you left something behind" cart-abandonment trigger or a curated Skin Care recommendation email is appropriate. Do **not** send a panic discount — it's not needed and would undervalue the relationship. Also enrol them in the loyalty programme immediately.

---

## Case 3 — CUST00004: Dormant by Recency, One Visit This Month

**Segment:** Dormant | **Actual churn:** Yes (churned)

| Signal | Value |
|---|---|
| Recency | 131 days |
| Frequency (180d) | 1 order |
| Monetary (180d) | ₹1,604 |
| Avg discount | 16% |
| Sessions (30d) | 1 |
| Last visit | 14 days ago |
| Support tickets | None |
| Loyalty tier | Not Enrolled |

**The conflict:** 131-day recency correctly flags this as Dormant, but the customer placed a ₹1,604 order in May (not a cheap, trial order) and has dropped by for one session recently — which is more than most truly dormant customers show. No bad support experience to blame.

**Decision:** Worth a single reactivation email. The one session suggests some residual brand awareness. A personalised Skin Care replenishment message ("It's been a while since your May order — ready for a refill?") combined with free shipping could convert. If no response in 14 days, suppress. Budget: ₹5–₹10. This is not a guaranteed win, but the spend profile justifies one attempt.

---

## Case 4 — CUST00126: New Customer, Extreme Discount, Active Visitor

**Segment:** New / Low Engagement | **Actual churn:** Yes (churned)

| Signal | Value |
|---|---|
| Recency | 57 days |
| Frequency (180d) | 1 order |
| Monetary (180d) | ₹920 |
| Avg discount | **60%** |
| Sessions (30d) | 5 |
| Last visit | 3 days ago |
| Support tickets | None |
| Loyalty tier | Silver |

**The conflict:** This customer is still visiting (5 sessions, last visit 3 days ago) and holds a Silver loyalty tier, but their second purchase was at 60% off — and they churned anyway. The high discount signals that this customer may only buy during deep sales events.

**Decision:** Do not send a discount. The customer is visiting — the intent may be there. Send a value-based engagement email (personalised Skin Care guide, routine tips) to test non-discount interest. If no purchase in 21 days, include a modest 15% offer as a second attempt. The goal is to determine whether this customer can be trained off discounts before committing campaign budget.

---

## Case 5 — CUST00194: Discount Sensitive, But Highly Engaged and Didn't Churn

**Segment:** Discount Sensitive | **Actual churn:** No (did not churn)

| Signal | Value |
|---|---|
| Recency | 80 days |
| Frequency (180d) | 3 orders (post-cutoff) |
| Monetary (180d) | ₹2,968 |
| Avg discount | 41% |
| Sessions (30d) | **13** |
| Last visit | 3 days ago |
| Return rate | 33% |
| Loyalty tier | Not Enrolled |

**The conflict:** On discount alone, CUST00194 looks like a discount-chaser. But 13 sessions in 30 days and a visit 3 days ago suggests this customer is genuinely engaged with the brand — not just logging in for sale events. They spent nearly ₹3,000 in 180 days across multiple categories and their most recent rating was 5 stars.

**Decision:** Do not treat as a standard discount-sensitive customer. Enrol immediately in the loyalty programme — the engagement level suggests they would find value in it. Test a bundle offer or "earn points on next order" campaign before resorting to a percentage discount. The 33% return rate bears watching, but overall the profile is more loyal than the segment label implies.

---

## Case 6 — CUST00030: Champion with a Complaint Problem

**Segment:** Champions | **Actual churn:** No (did not churn)

| Signal | Value |
|---|---|
| Recency | 5 days |
| Frequency (180d) | 5 orders |
| Monetary (180d) | ₹2,820 |
| Avg discount | 36% |
| Sessions (30d) | 11 |
| Support tickets (90d) | **2 (100% negative sentiment)** |
| Loyalty tier | Gold |

**The conflict:** CUST00030 is a textbook Champion by RFM — ordered 5 days ago, 5 purchases, high spend, 11 sessions. They did not churn. But 2 negative-sentiment support tickets in the last 90 days is a warning sign that the standard "Champions don't need intervention" rule doesn't apply here.

**Decision:** Do not send a standard appreciation email and call it done. Escalate to a senior support agent to review the 2 tickets, understand the recurring issue, and send a personal resolution note. A small goodwill credit (₹200–₹300 off next order or loyalty point top-up) acknowledging the difficulty would be appropriate — not as a discount, but as an apology. Losing a Champion to an unresolved support problem would be far more costly than the gesture.

---

## Case 7 — CUST00027: At-Risk with a 100% Return Rate

**Segment:** At-Risk | **Actual churn:** No (did not churn)

| Signal | Value |
|---|---|
| Recency | 70 days |
| Frequency (180d) | 1 order |
| Monetary (180d) | ₹2,128 |
| Avg discount | 30% |
| Sessions (30d) | 11 |
| Last visit | 18 days ago |
| Support tickets | 1 (negative) |
| Return rate | **100%** |
| Loyalty tier | Not Enrolled |

**The conflict:** CUST00027 placed one order in the 180d window — a ₹2,128 Fragrance purchase — and returned it with a 1-star rating and a negative support ticket. By RFM they are At-Risk, but they have 11 sessions in September and are clearly still browsing. They didn't churn, which is somewhat surprising given the full return.

**Decision:** The session activity suggests they want to try again but lost trust in their last purchase. The priority action is to resolve whatever went wrong with the Fragrance order — a personal follow-up offering a product exchange or a guided recommendation for an alternative would be high-value. A generic win-back discount email would likely be ignored or backfire. This customer needs a quality signal, not a price incentive.

---

## Case 8 — CUST00684: Gold Loyalty, But Quietly Fading

**Segment:** Dormant | **Actual churn:** Yes (churned)

| Signal | Value |
|---|---|
| Recency | 140 days |
| Frequency (180d) | 1 order |
| Monetary (180d) | ₹547 |
| Sessions (30d) | 2 |
| Last visit | 2 days ago |
| Support tickets | None |
| Loyalty tier | **Gold** |

**The conflict:** CUST00684 holds Gold loyalty status but has become Dormant — a common failure mode where customers were enrolled in a programme but the programme didn't retain them. They visited 2 days ago (very recent) and have no complaints on record.

**Decision:** The Gold loyalty status and recent visit create a narrow window to act. A personalised email reminding them of their Gold status benefits — "You have Gold rewards waiting" — combined with a category-specific recommendation (they've bought Skin Care, Fragrance, and Makeup across their history) could prompt re-engagement. This is more a loyalty programme activation problem than a discount problem. If they don't respond within 21 days, downgrade their priority and reduce spend.

---

## Case 9 — CUST00090: Discount Sensitive, But Platinum Loyal and Zero Returns

**Segment:** Discount Sensitive | **Actual churn:** No (did not churn)

| Signal | Value |
|---|---|
| Recency | 80 days |
| Frequency (180d) | 4 orders |
| Monetary (180d) | ₹1,966 |
| Avg discount | 38% |
| Sessions (30d) | 5 |
| Category diversity | 3 categories |
| Support tickets | None |
| Return rate | 0% |
| Loyalty tier | **Platinum** |

**The conflict:** 38% average discount places this customer in Discount Sensitive. But they hold Platinum loyalty status, have zero returns, no support complaints, buy across 3 product categories, and give 4–5 star ratings consistently. This is a genuinely satisfied multi-category buyer who happens to time purchases around offers.

**Decision:** Do not treat as a discount-dependency risk. This customer uses discounts strategically but stays with the brand. The priority action is to leverage their Platinum status — exclusive access, early launch invites, a Platinum member "thank you" gesture — not to wean them off discounts aggressively. The 80-day recency is the only concern; a Platinum "we'd love to see you" nudge email with no hard sell is appropriate.

---

## Case 10 — CUST00036 (revisited as a second angle): The Zero-Session Trap in Loyal Segment

*(This case is distinct from Case 1 — it focuses on a different analytical dimension of the same customer.)*

**Segment:** Loyal Customers | **Decision angle:** Digital re-engagement

CUST00036 has 4 purchases in 180 days and last ordered 27 days ago — which keeps them in Loyal Customers. But **zero sessions in the last 30 days** combined with a negative support experience and a returned order means the brand has no digital channel left to reach this customer if email is also ignored.

**Decision:** In addition to the personal customer service outreach recommended in Case 1, the CRM team should check whether CUST00036 has the mobile app installed. If not, an SMS (they have marketing consent) is the only remaining channel. The message must address the product issue — not promote a sale. This case illustrates why "session = 0" within a Loyal segment should always be flagged for manual review rather than handled by an automated campaign.

---

## Summary Table

| # | Customer | Segment | Actual Churn | Key Conflict | Recommended Action |
|---|---|---|---|---|---|
| 1 | CUST00036 | Loyal | Yes | Negative ticket + 1-star return | Personal CS outreach, not a discount email |
| 2 | CUST00026 | At-Risk | No | 14 sessions — clearly browsing | Cart nudge + loyalty enrolment |
| 3 | CUST00004 | Dormant | Yes | One recent session, good past spend | Single reactivation email, free shipping |
| 4 | CUST00126 | New / Low | Yes | 60% discount buyer, still visiting | Value content first, discount only as fallback |
| 5 | CUST00194 | Discount Sensitive | No | 13 sessions, high spend, 5-star rating | Loyalty enrolment + bundle offer |
| 6 | CUST00030 | Champions | No | 2 negative-sentiment tickets | Escalate to senior CS, goodwill credit |
| 7 | CUST00027 | At-Risk | No | 100% return rate + 11 sessions | Product exchange offer, personalised guidance |
| 8 | CUST00684 | Dormant | Yes | Gold tier, visited 2 days ago | Loyalty activation email, category recommendation |
| 9 | CUST00090 | Discount Sensitive | No | Platinum + zero returns + 3 categories | Platinum perks, no aggressive discount weaning |
| 10 | CUST00036 | Loyal | Yes | Zero sessions + only remaining channel = SMS | SMS outreach addressing product issue |
