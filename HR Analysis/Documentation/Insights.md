# Key Business Insights – HR Analytics Dashboard

> **Source note:** The observations below are based on the dashboard screenshot and its displayed, rounded values. The underlying dataset and PBIX were not inspected, so these are descriptive observations rather than independently verified findings.

## 1. Workforce overview

| KPI | Dashboard value |
|---|---:|
| Total Employees | 22K |
| Active Employees | 19K |
| Terminated Employees | 3K |
| Average Age | 38.43 |

The dashboard provides a high-level view of workforce size, current active employees, terminated employees, and average employee age.

## 2. Employee distribution by location / work mode

| Category | Employees | Share |
|---|---:|---:|
| Headquarters | 16.72K | 75.25% |
| Remote | 5.5K | 24.75% |

The displayed distribution indicates that most employees are associated with Headquarters, while approximately one-quarter are associated with Remote.

## 3. Employees by department

- Engineering is the largest department in the displayed department chart.
- Accounting is the next-largest department in the displayed chart.
- The remaining departments are shown at comparatively smaller levels.

Use the underlying data to verify exact department counts before quoting them.

## 4. Hiring trend over time

- The line chart displays hiring activity across the years 2000–2020.
- The first plotted year appears substantially lower than the following years.
- After the early increase, the displayed annual hiring values appear comparatively stable, with some variation.

Check whether the first year is a partial year and confirm the date aggregation before drawing conclusions about long-term hiring patterns.

## 5. Suggested questions for further analysis

- Which departments have the highest proportion of terminated employees?
- How does the active workforce vary by gender and department?
- Has the share of remote employees changed over time?
- Which years had the highest and lowest hiring counts?
- How do age distributions differ across departments?

These questions require analysis of the underlying dataset and are not answered by the screenshot alone.

## 6. Interpretation notes

- The dashboard values are rounded as displayed (for example, 22K and 16.72K).
- Terminated Employees is a headcount, not an attrition rate.
- Do not infer reasons for termination or hiring changes from these visuals alone.
- Validate all values, filters, date ranges, and measure definitions in Power BI before using the findings in a formal report.
