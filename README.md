# Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation

## Business Problem Statement

A subscription-based digital product company introduced a new onboarding and activation campaign to improve the experience of new users. To evaluate its effectiveness, users were randomly assigned to one of two groups:

- **Control Group:** Existing onboarding experience
- **Treatment Group:** New onboarding and activation campaign

The leadership team must determine whether the new onboarding campaign should replace the existing experience for all future users.

The objective of this project is to analyze the experiment results, identify whether the treatment performs better than the control, and provide a data-driven recommendation supported by statistical analysis and business metrics.

---

# Dataset Description

The dataset contains user-level information collected during the A/B experiment. Each record represents a single user and includes information about their onboarding journey, engagement, conversion, and post-conversion behaviour.

The dataset includes:

- User ID
- Experiment Group
- Landing Page Visit
- Trial Started
- Onboarding Completed
- Paid Conversion
- Revenue
- Engagement Score
- Days to Convert
- Refund Requested
- Support Tickets
- Region
- Device Type
- Traffic Source
- Plan Type

Before beginning the analysis, the dataset was validated to ensure that it was suitable for experimentation.

> **Data preparation and validation are documented in the "Task 4: Clean and Prepare Experiment Data" section below.**

---

# North Star Metric

## Selected Metric

**Activation Rate (Onboarding Completion Rate)**

Activation Rate measures the percentage of users who successfully complete the onboarding process and reach the product's activation milestone.

This metric was selected because it directly measures the success of the onboarding experience. Improving Activation Rate increases the likelihood that users will continue engaging with the product, convert into paying customers, and contribute to long-term business growth.

### Supporting Metrics

The following KPIs were also evaluated during the analysis:

- Paid Conversion Rate
- Trial Start Rate
- Landing Page Visit Rate
- Average Revenue per User
- Engagement Score

These metrics provide additional business context but are influenced by factors beyond onboarding and therefore were not selected as the North Star Metric.

---

# KPI Tree Summary

The KPI framework was designed around the North Star Metric.

### North Star Metric

- Activation Rate (Onboarding Completion Rate)

### Primary KPI Drivers

- User Acquisition
- Onboarding Success
- Early Product Engagement

### Supporting KPIs

- Landing Page Visit Rate
- Trial Start Rate
- Paid Conversion Rate
- Average Revenue per User
- Engagement Score

### Guardrail Metrics

- Refund Rate
- Support Ticket Rate
- Average Days to Convert
- Engagement Score
- Revenue Quality

These guardrail metrics ensure that improvements in activation do not negatively affect customer experience or overall business performance.

---

# Task 4: Clean and Prepare Experiment Data

*(Keep the complete Task 4 section exactly as you have already written it.)*

---

# Experiment Analysis Approach

The experiment analysis followed a structured workflow:

1. Validated and prepared the dataset.
2. Calculated summary metrics for the Control and Treatment groups.
3. Compared the primary and supporting KPIs.
4. Performed segment-level analysis across Region, Device Type, and Traffic Source.
5. Conducted a Two-Proportion Z-Test using Activation Rate as the primary metric.
6. Evaluated guardrail metrics before making the final recommendation.

---

# Hypothesis Test Summary

A Two-Proportion Z-Test was performed using the Activation Rate as the primary success metric.

### Hypotheses

- **Null Hypothesis (H₀):** There is no statistically significant difference in Activation Rate between the Control and Treatment groups.
- **Alternative Hypothesis (H₁):** There is a statistically significant difference in Activation Rate between the Control and Treatment groups.

### Test Results

| Metric | Value |
|---------|------:|
| Test Type | Two-Proportion Z-Test |
| Significance Level | 0.05 |
| Z-Statistic | 2.7433 |
| P-Value | 0.00608 |

Since the p-value is less than **0.05**, the null hypothesis was rejected.

The statistical evidence indicates that the new onboarding campaign significantly improves the onboarding completion rate compared with the existing onboarding experience.

---

# Guardrail Metrics Considered

Although the Treatment group achieved a significant improvement in the North Star Metric, the final recommendation was not based solely on conversion improvement.

The following guardrail metrics were evaluated throughout the experiment:

- Refund Rate
- Support Ticket Rate
- Average Days to Convert
- Engagement Score
- Revenue Quality

These metrics were reviewed to ensure that the new onboarding campaign improves activation without negatively affecting customer satisfaction, operational performance, or overall business health.

---

# Final Recommendation

Based on the experiment results, the new onboarding campaign is recommended for rollout to all users.

This recommendation is supported by:

- A statistically significant improvement in the North Star Metric.
- Higher onboarding completion in the Treatment group.
- Stable guardrail metrics.
- Positive performance across multiple customer segments.

Continued monitoring is recommended after deployment to validate long-term customer engagement and business performance.

---

# Assumptions and Limitations

## Assumptions

- Users were randomly assigned to the Control and Treatment groups.
- The experiment accurately represents user behaviour during the testing period.
- The collected data is complete and reliable.

## Limitations

- The analysis focuses on short-term onboarding performance.
- Long-term customer retention and customer lifetime value were not evaluated.
- Customer behaviour may change over time.
- Additional monitoring after rollout is recommended.

---

# Screenshots Included

The repository includes the following screenshots:

| Screenshot | Description |
|------------|-------------|
| `summary_metrics.png` | Comparison of summary metrics between the Control and Treatment groups |
| `hypothesis_test_output.png` | Statistical test output showing the hypothesis test calculations and p-value |
| `kpi_tree_preview.png` | Preview of the KPI Tree used in the analysis |

---

# Repository Structure

```text
part2_kpi_experiment/
├── data/
│   └── campaign_experiment_data.xlsx
├── analysis/
│   ├── experiment_analysis.xlsx
│   └── hypothesis_test_notes.md
├── outputs/
│   ├── experiment_summary.xlsx
│   ├── kpi_tree.png
│   └── recommendation_memo.md
├── screenshots/
│   ├── summary_metrics.png
│   ├── hypothesis_test_output.png
│   └── kpi_tree_preview.png
└── README.md
```