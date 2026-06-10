# A/B Testing Analysis: Advertisement vs. PSA Campaign

## Project Overview

This project analyzes the effectiveness of a digital advertising campaign using A/B testing. The objective was to determine whether exposure to advertisements increased user conversion rates compared to a Public Service Announcement (PSA) control group.

## Dataset

The dataset contains user-level experiment data divided into two groups:

* **Advertisement Group:** 564,577 users (96.0%)
* **PSA Group (Control):** 23,524 users (4.0%)

Although the groups are imbalanced, the control group remains sufficiently large to support reliable statistical analysis and hypothesis testing.

## Methodology

The analysis consisted of:

1. Comparing conversion rates between the Advertisement and PSA groups.
2. Performing a two-proportion z-test to evaluate statistical significance.
3. Analyzing conversion rates by day of the week.
4. Examining conversion behavior by hour of the day.

## Key Findings

### Overall Conversion Performance

The Advertisement group achieved a conversion rate that was **42.46% higher** than the PSA group, suggesting that ad exposure substantially increased the likelihood of conversion.

### Statistical Significance Testing

A two-proportion z-test was conducted to compare conversion rates between the two groups.

* **Z-statistic:** -7.37
* **P-value:** 1.71 × 10⁻¹³

Since the p-value is significantly below the 0.05 threshold, the null hypothesis was rejected. The results provide strong evidence that the advertising campaign generated a statistically significant improvement in conversions compared to the PSA campaign.

### Conversion Rate by Day of Week

Conversion rates were analyzed across all days of the week. The Advertisement group consistently outperformed the PSA group on every day, indicating that the positive impact of advertising was stable throughout the week.

### Conversion Rate by Hour of Day

Hourly conversion analysis revealed clear behavioral patterns:

* The Advertisement group achieved higher conversion rates during most hours of the day.
* Peak conversion occurred at **16:00**, reaching **3.09%**.
* Conversion rates were lowest during the early morning hours, suggesting reduced user responsiveness overnight.

These findings indicate that both ad exposure and timing play important roles in driving user conversions.

## Conclusion

The analysis demonstrates that the advertising campaign significantly improved conversion performance compared to the PSA control group. The effect was statistically significant and remained consistent across different days and hours. 
