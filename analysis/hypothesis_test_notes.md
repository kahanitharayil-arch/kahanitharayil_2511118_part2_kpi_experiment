# Hypothesis Test Notes

# A/B Experiment Analysis

## Business Background

The company conducted an A/B experiment to evaluate whether a redesigned onboarding and activation campaign performs better than the existing onboarding process. The primary objective of the experiment is to increase the number of users who convert into paid subscribers while maintaining a positive user experience.

Users were randomly assigned into two independent groups:

* **Control Group** – Existing onboarding experience
* **Treatment Group** – New onboarding and activation campaign

Before launching the new onboarding flow to all users, leadership requires statistical evidence that the observed improvement is genuine and not caused by random variation. In addition to conversion performance, several guardrail metrics must also be analysed to ensure the new onboarding process does not negatively impact customer satisfaction or business performance.

---

# Business Decision

The key business decision is:

**Should the company launch the new onboarding campaign to all users?**

To answer this question, the experiment focuses on determining whether the Treatment group significantly improves the company's primary business KPI while ensuring that important customer experience metrics remain healthy.

---

# Primary Metric Being Tested

## Paid Conversion Rate

The primary metric selected for hypothesis testing is **Paid Conversion Rate**.

**Definition**

Paid Conversion Rate measures the percentage of users who successfully become paying subscribers after completing the onboarding journey.

[
\text{Paid Conversion Rate}=\frac{\text{Number of Paid Users}}{\text{Total Users}} \times100
]

---

# Why This Metric Was Chosen

Paid Conversion Rate was selected because it directly aligns with the company's business objective of increasing subscription revenue.

Unlike supporting metrics such as onboarding completion or engagement score, paid conversion reflects whether users ultimately generate revenue for the business.

An increase in paid conversion generally leads to:

* Higher Monthly Recurring Revenue (MRR)
* Improved Customer Lifetime Value (CLV)
* Better return on marketing investment
* Sustainable business growth

Although supporting KPIs help explain customer behaviour, Paid Conversion Rate provides the clearest indication of whether the new onboarding campaign is successful.

---

# Hypotheses

## Null Hypothesis (H₀)

There is **no statistically significant difference** in Paid Conversion Rate between the Control group and the Treatment group.

[
H_0 : p_{Control}=p_{Treatment}
]

This assumes that any observed difference in conversion occurred purely because of random sampling variation.

---

## Alternative Hypothesis (H₁)

The Treatment group has a **higher Paid Conversion Rate** than the Control group.

[
H_1 : p_{Treatment}>p_{Control}
]

This reflects the expectation that the redesigned onboarding experience improves user activation and increases paid subscriptions.

---

# Type of Test

A **One-Tailed Two-Proportion Z-Test** was used.

This statistical test was selected because:

* Two independent groups are being compared.
* Paid Conversion is a binary outcome (Converted / Not Converted).
* The sample sizes are sufficiently large.
* The business objective is specifically to determine whether the Treatment performs **better** than the Control rather than simply determining whether any difference exists.

---

# Significance Level

The hypothesis test uses a significance level of:

**α = 0.05 (5%)**

This is a commonly accepted threshold in business analytics and A/B testing.

Using a 5% significance level means that there is only a 5% chance of incorrectly concluding that the Treatment is better when it actually is not.

---

# Summary of Test Inputs

The following values were used in the hypothesis test.

| Metric               | Control | Treatment |
| -------------------- | ------: | --------: |
| Total Users          |     690 |       710 |
| Paid Conversions     |      22 |        50 |
| Paid Conversion Rate |   3.19% |     7.04% |

The Treatment group achieved more than double the paid conversion rate of the Control group, indicating a potentially meaningful business improvement.

---

# Test Output

A One-Tailed Two-Proportion Z-Test produced the following statistical results.

| Test Output        | Result                |
| ------------------ | --------------------- |
| Statistical Test   | Two-Proportion Z-Test |
| Z-Score            | 3.264                 |
| P-Value            | 0.00055               |
| Significance Level | 0.05                  |

---

# Decision Rule

The decision rule for this experiment is:

* **If P-value < 0.05 → Reject the Null Hypothesis**
* **If P-value ≥ 0.05 → Fail to Reject the Null Hypothesis**

Since:

**P-value = 0.00055**

and

**0.00055 < 0.05**

the Null Hypothesis is rejected.

---

# Interpretation of the Statistical Results

The statistical analysis indicates that the increase in Paid Conversion Rate observed in the Treatment group is statistically significant.

Because the probability of obtaining these results by chance is extremely small, there is strong evidence that the redesigned onboarding campaign genuinely improves paid conversion.

From a business perspective, this means that implementing the new onboarding experience is likely to increase subscription revenue rather than simply producing random fluctuations in performance.

---

# Business Interpretation

The Treatment group achieved:

* Higher Paid Conversion Rate
* Higher Average Engagement Score
* Faster Average Days to Convert
* Slightly higher Revenue per User

These improvements suggest that the redesigned onboarding journey helps users understand the product more quickly and encourages them to subscribe earlier.

However, the final business recommendation should not rely solely on conversion improvements. Other operational and customer experience metrics must also be evaluated before launching the campaign.

---

# Guardrail Metric Evaluation

## 1. Refund Rate

Refund Rate measures the percentage of users requesting refunds after purchasing a subscription.

The Treatment group showed a slight increase in refund requests compared to the Control group.

Although the increase is relatively small, it indicates that some users may have subscribed before fully understanding the product or later became dissatisfied.

### Business Risk

If refund rates continue increasing after rollout, revenue quality could decline despite higher conversion.

**Risk Level:** Low

---

## 2. Support Ticket Rate

Support Ticket Rate measures the percentage of users requiring customer support after onboarding.

The Treatment group experienced a noticeable increase in support tickets.

Possible reasons include:

* Users needing additional onboarding assistance.
* Confusing onboarding instructions.
* Questions regarding new product features.
* Technical issues encountered during activation.

### Business Risk

Higher support volume increases operational costs and may reduce customer satisfaction if issues are not resolved quickly.

This metric should be monitored closely during rollout.

**Risk Level:** Medium

---

## 3. Average Days to Convert

The Treatment group converted more quickly than the Control group.

A shorter conversion period benefits the business because users begin generating subscription revenue earlier.

### Business Impact

* Faster customer activation.
* Improved cash flow.
* Reduced risk of users abandoning the onboarding journey.

This represents a positive outcome rather than a business risk.

**Risk Level:** None

---

## 4. Average Engagement Score

Users exposed to the Treatment campaign achieved a higher engagement score.

Higher engagement indicates that customers interact more actively with the product after onboarding, increasing the likelihood of long-term retention and continued subscription.

This metric supports the conclusion that the Treatment campaign improves overall product adoption rather than simply increasing short-term purchases.

**Risk Level:** None

---

## 5. Revenue Quality

Average Revenue per User increased slightly in the Treatment group.

Although this is a positive indicator, revenue quality should continue to be monitored after launch to ensure that increased conversions are not followed by cancellations or refunds.

Future experiments should also evaluate Customer Lifetime Value (CLV) to confirm long-term profitability.

**Risk Level:** Low

---

## 6. Segment-Level Performance

The experiment also examined performance across customer segments such as Region, Device Type and Plan Type.

The Treatment campaign demonstrated improved conversion across all major segments without showing any major declines in specific customer groups.

This consistency increases confidence that the redesigned onboarding process performs well across a broad customer base rather than benefiting only one segment.

**Risk Level:** Very Low

---

# Overall Conclusion

The hypothesis test provides strong statistical evidence that the redesigned onboarding campaign performs significantly better than the existing onboarding process.

The Treatment group achieved a substantially higher Paid Conversion Rate, and the very low P-value (0.00055) confirms that the improvement is unlikely to have occurred by chance.

In addition to stronger conversion performance, users in the Treatment group demonstrated higher engagement levels, converted more quickly, and generated slightly higher revenue per user.

Although the increase in Support Ticket Rate should be monitored carefully after launch, the overall business benefits outweigh the observed risks.

Based on both the statistical findings and the evaluation of guardrail metrics, the experiment supports proceeding with the new onboarding campaign while continuing to monitor customer experience and operational performance during rollout.
