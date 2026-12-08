
# 📊 HR Analytics Dashboard – Power BI

## 1. Project Overview

The HR Analytics Dashboard is an interactive business intelligence project developed using Microsoft Power BI.

The project analyzes workforce data, employee status, hiring trends, department distribution and work location to understand overall workforce composition and support data-driven human resource management.

## 2. Project Objectives

- Analyze the overall employee workforce.
- Monitor active and terminated employees.
- Understand employee age distribution.
- Analyze employee hiring trends over time.
- Identify departments with the highest employee count.
- Analyze employee distribution by work location.
- Provide insights to support HR and workforce planning decisions.

## 3. Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- CSV Dataset
- GitHub

## 4. Dataset Description

**Dataset:** HR Analytics Dataset

The dataset contains employee-related information, including:

- Employee ID
- Employee Age
- Gender
- Department
- Employment Status
- Hire Date
- Location
- Work Mode

*Note: Verify these fields against your actual dataset before publishing.*

## 5. Data Cleaning and Transformation

Data preparation was performed using Power Query.

Activities included:

- Checking column names.
- Correcting data types.
- Checking missing values.
- Identifying duplicate records.
- Validating employee information.
- Standardizing categorical values.
- Preparing data for visualization.

## 6. Key Performance Indicators (KPIs)

The dashboard includes:

1. Total Employees
2. Active Employees
3. Terminated Employees
4. Average Age

## 7. Dashboard Visualizations

The dashboard contains the following visualizations:

| Visualization | Purpose |
|---|---|
| Line Chart | Hiring Trend Over Time |
| Horizontal Bar Chart | Employees by Department |
| Doughnut Chart | Employee Distribution by Work Mode |
| KPI Cards | Overall Workforce Performance |
| Slicers | Gender, Department and Location Filtering |

## 8. DAX Measures

DAX was used to calculate important HR metrics such as:

- Total Employees
- Active Employees
- Terminated Employees
- Average Age
- Employee Count
- Employees by Location
- Hiring Trend

Refer to `Documentation/DAX_Measures.md` for the formulas and explanations.

## 9. Key Business Insights

- The dashboard displays approximately 22K total employees.
- Approximately 19K employees are active.
- Approximately 3K employees are terminated.
- The average employee age is 38.43 years.
- Engineering represents the largest department in the employee distribution chart.
- Headquarters accounts for 75.25% of the displayed workforce.
- Remote employees account for 24.75%.
- Hiring activity appears relatively stable across most of the displayed years after the initial year.

Refer to `Documentation/Insights.md` for detailed findings.

## 10. Project Structure

```text
HR-Analytics-Dashboard/
│
├── HR_Analytics_Dashboard.pbix
│
├── Dataset/
│   └── HR_Analytics.csv
│
├── Screenshots/
│   └── HR_Dashboard.png
│
├── Documentation/
│   ├── DAX_Measures.md
│   ├── Data_Dictionary.md
│   └── Insights.md
│
└── README.md
```

## 11. How to Run the Project

1. Download or clone this repository.
2. Install Microsoft Power BI Desktop.
3. Open `HR_Analytics_Dashboard.pbix`.
4. If required, update the dataset source path.
5. Refresh the data.
6. Explore the dashboard using the available slicers and filters.

## 12. Project Outcome

Developed an interactive one-page HR Analytics dashboard to monitor workforce composition, analyze employee status, evaluate department-wise distribution, visualize hiring trends and understand work location distribution.

The project demonstrates practical skills in data cleaning, data transformation, DAX calculations, data visualization and business analysis using Microsoft Power BI.

## 13. Author

**N. Gokul Aadesh**

Data Analyst | Power BI | SQL | Excel | Python

