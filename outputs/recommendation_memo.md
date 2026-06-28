# Recommendation Memo

## Executive Summary

This report presents the findings of an A/B experiment conducted to evaluate the effectiveness of a new onboarding and activation campaign for a subscription-based digital product. The primary objective of the experiment was to determine whether the new onboarding experience (Treatment) performed better than the existing onboarding process (Control) in encouraging users to become paying customers while maintaining a positive user experience.

The experiment results indicate that the Treatment group achieved a significantly higher paid conversion rate compared to the Control group. In addition to improved conversions, the Treatment group also demonstrated higher engagement scores, faster conversion times, and a slight increase in average revenue per user. These findings suggest that the redesigned onboarding experience successfully helps users understand the product more quickly and encourages them to subscribe.

However, the analysis also identified an increase in support ticket rate and a small increase in refund requests within the Treatment group. Although these increases are relatively small compared to the improvement in conversion, they should not be ignored because they may indicate usability issues or customer confusion during onboarding.

Based on the overall business performance and statistical evidence, the recommendation is to **launch the new onboarding campaign with continuous monitoring of customer experience metrics** rather than performing an immediate unrestricted rollout.

---

# Business Problem

The company introduced a redesigned onboarding and activation campaign with the goal of improving user activation and increasing the number of users converting into paid subscribers.

Leadership must now decide whether this new onboarding experience should replace the current onboarding process for all users.

This decision affects several departments including Product, Marketing, Customer Success, and Revenue Operations. A successful launch could increase subscription revenue and customer growth, while an unsuccessful launch could negatively impact customer satisfaction and increase operational costs.

Before making a business decision, leadership requires evidence that:

* The Treatment group performs better than the Control group.
* The improvement is statistically significant rather than caused by random variation.
* Customer experience is not negatively affected.
* Revenue growth is sustainable over time.
* The results are consistent across different customer segments.

---

# North Star Metric

## Selected North Star Metric: Paid Conversion Rate

The North Star Metric selected for this experiment is **Paid Conversion Rate**, which measures the percentage of users who successfully convert from free users or trial users into paying subscribers.

This metric was selected because it has the strongest connection to the company's primary business objective: generating recurring subscription revenue. While other metrics provide useful insights into user behaviour, paid conversion directly reflects whether the onboarding experience is successfully encouraging customers to purchase the product.

An improvement in this metric contributes directly to business growth by increasing Monthly Recurring Revenue (MRR), Customer Lifetime Value (CLV), and overall profitability.

Supporting metrics such as trial starts, onboarding completion, engagement score, revenue per user, and average days to convert help explain *why* paid conversion changes, but they do not individually represent overall business success.

However, focusing only on paid conversion could be risky. If the company aggressively optimises conversion without considering customer satisfaction, users may convert initially but later request refunds, generate support tickets, or cancel subscriptions. Therefore, guardrail metrics must also be evaluated before making a rollout decision.

---

# KPI Tree Summary

The KPI Tree developed for this project demonstrates how improvements in user acquisition, onboarding quality, and product engagement contribute to the North Star Metric.

The three primary KPI drivers are:

### 1. User Acquisition

This measures how effectively potential customers enter the onboarding journey.

Supporting drivers include:

* Landing Page Visit Rate
* Trial Start Rate

---

### 2. Onboarding Success

This measures whether users successfully complete the onboarding process and reach activation.

Supporting drivers include:

* Onboarding Completion Rate
* Activation Step Completion

---

### 3. Early Product Engagement

This measures whether users actively interact with the product after onboarding.

Supporting drivers include:

* Engagement Score
* Average Days to Convert

---

The KPI Tree also includes several important guardrail metrics:

* Refund Rate
* Support Ticket Rate
* Revenue Quality
* User Retention (future monitoring)

These guardrail metrics ensure that improvements in conversion do not come at the expense of customer satisfaction or long-term business performance.

---

# Experiment Result Summary

The experiment compared 690 users in the Control group with 710 users in the Treatment group.

Overall, the Treatment group demonstrated stronger performance across most business metrics.

### Key Results

* Paid Conversion Rate increased from **3.19%** in the Control group to **7.04%** in the Treatment group.
* Average Revenue per User increased from **51.97** to **54.25**.
* Average Engagement Score improved from **57.03** to **62.94**.
* Average Days to Convert decreased from **8.86 days** to **6.40 days**, indicating that users converted more quickly after experiencing the new onboarding process.

These improvements suggest that the redesigned onboarding journey successfully guides users toward understanding the product faster and motivates them to subscribe earlier.

Although Landing Page Visit Rate and Trial Start Rate remained relatively stable between groups, improvements later in the customer journey demonstrate that the Treatment experience is more effective after users begin interacting with the product.

---

# Hypothesis Test Interpretation

A One-Tailed Two-Proportion Z-Test was conducted using Paid Conversion Rate as the primary evaluation metric.

### Hypotheses

**Null Hypothesis (H₀):**

There is no significant difference in paid conversion between the Control and Treatment groups.

**Alternative Hypothesis (H₁):**

The Treatment group has a higher paid conversion rate than the Control group.

The statistical analysis produced the following results:

* Z-Score = **3.264**
* P-Value = **0.00055**
* Significance Level = **0.05**

Since the p-value is considerably lower than the significance level, the Null Hypothesis is rejected.

This means there is strong statistical evidence that the observed increase in paid conversion is unlikely to have occurred due to random chance. Instead, the new onboarding campaign is likely responsible for the improvement.

Therefore, from a statistical perspective, the Treatment group clearly outperformed the Control group.

---

# Guardrail Metric Analysis

While paid conversion improved substantially, a business decision should never rely on a single success metric.

Several guardrail metrics were analysed to ensure the experiment did not negatively impact customer experience.

### 1. Refund Rate

The refund rate increased slightly in the Treatment group.

Although the increase is relatively small, it suggests that a small number of customers may have subscribed before fully understanding the product or later became dissatisfied.

The refund rate should continue to be monitored after launch to ensure it does not increase further.

---

### 2. Support Ticket Rate

Support ticket rate increased noticeably in the Treatment group.

This suggests that while more users completed onboarding successfully, they also required additional assistance after activation.

Possible reasons include:

* Confusing onboarding instructions
* New product features generating customer questions
* Missing educational content
* Technical issues during onboarding

The Product and Customer Success teams should investigate the most common support requests before performing a complete rollout.

---

### 3. Engagement Score

The Treatment group achieved a higher average engagement score than the Control group.

Higher engagement indicates that users are interacting more actively with the product after onboarding, increasing the likelihood of long-term retention and continued subscription.

This is a strong positive indicator because engagement often predicts customer lifetime value.

---

### 4. Average Days to Convert

Users in the Treatment group converted more quickly than users in the Control group.

Reducing the time required for conversion benefits the business by accelerating revenue generation and reducing the risk of losing users before they become paying customers.

---

# Segment-Level Insights

The experiment also examined performance across different customer segments.

### Regional Performance

Paid conversion improved across all major regions, suggesting that the onboarding redesign benefits users regardless of geographical location.

The North region showed one of the strongest improvements, while the South and East regions also experienced meaningful gains.

This consistency increases confidence that the campaign can scale successfully.

---

### Device Type

The Treatment group showed improved performance across Desktop, Mobile, and Tablet users.

The improvement among Mobile users is particularly encouraging because mobile devices represent a significant portion of new customer acquisition.

This suggests that the redesigned onboarding process performs well across multiple platforms.

---

### Plan Type

The Treatment group demonstrated higher conversion across different subscription plans.

This indicates that the onboarding improvements positively influence purchasing behaviour regardless of which pricing plan users eventually select.

---

# Final Recommendation

## Recommendation: Launch with Continuous Monitoring

Based on the overall experiment results, the recommendation is to **launch the new onboarding campaign**.

The Treatment group achieved a statistically significant improvement in paid conversion while also increasing user engagement, reducing conversion time, and generating slightly higher revenue per user.

Although the increase in support tickets and refund requests introduces some operational risk, these concerns do not outweigh the substantial improvement in conversion performance.

Instead of delaying the launch, the company should proceed with implementation while carefully monitoring customer experience metrics during the rollout.

---

# Risks and Limitations

Several limitations should be considered before making long-term strategic decisions.

* The experiment measures short-term behaviour only.
* Long-term customer retention was not included in the analysis.
* Customer satisfaction surveys were not available.
* Some behavioural changes may appear only after several weeks of product usage.
* Revenue quality should continue to be monitored after launch to ensure higher conversion translates into sustainable recurring revenue.

---

# Next Steps

To maximise the success of the rollout, the following actions are recommended:

1. Launch the new onboarding experience to all users using a phased rollout strategy.
2. Closely monitor refund rate, support ticket volume, and customer feedback during the first month after launch.
3. Analyse support ticket categories to identify common onboarding pain points.
4. Measure long-term retention metrics such as Day-30 and Day-90 retention.
5. Conduct follow-up A/B experiments to optimise specific onboarding screens, messaging, and activation steps.
6. Continue monitoring segment-level performance to ensure the campaign remains effective across different customer groups.

---

# Conclusion

The experiment provides strong statistical and business evidence that the redesigned onboarding campaign improves user conversion and early engagement. The Treatment group consistently outperformed the Control group across the primary success metric and several supporting KPIs. While customer support activity increased slightly, the overall business impact remains positive.

Considering both the statistical significance and business implications, the recommended decision is to **launch the new onboarding campaign with ongoing monitoring of guardrail metrics and continuous optimisation based on customer feedback.**
