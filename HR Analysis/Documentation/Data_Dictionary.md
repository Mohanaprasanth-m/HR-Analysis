# Data Dictionary – HR Analytics Dashboard

> **Important:** This is a suggested data dictionary inferred from the dashboard visuals. The source dataset and PBIX model were not inspected. Keep only fields that exist in your actual dataset and update names and definitions to match the source.

## 1. Suggested employee fields

| Field | Description | Example / expected format |
|---|---|---|
| EmployeeID | Unique employee identifier | Employee key or ID |
| Age | Employee age | Whole number |
| Gender | Employee gender category | As recorded in source |
| Department | Department or business function | Engineering, Accounting, etc. |
| Status | Employment status | Active / Terminated, if those are the source labels |
| HireDate | Employee hire date | Date |
| Location | Work location or work mode | Headquarters / Remote, if these are the source labels |

## 2. Dashboard KPIs

| KPI | Meaning shown in dashboard |
|---|---|
| Total Employees | Overall employee count |
| Active Employees | Count of active employees |
| Terminated Employees | Count of terminated employees |
| Average Age | Average employee age |

Validate the underlying calculation and inclusion rules for each KPI against the PBIX and source data.

## 3. Dashboard filters

The dashboard includes slicers for:

- Gender
- Department
- Location

## 4. Department categories

The department chart displays categories including:

- Engineering
- Accounting
- Sales
- Human Resources
- Training
- Services
- Business Development
- Research and Development
- Support
- Product Management
- Marketing
- Legal

Confirm the spelling and complete category list against the dataset.

## 5. Location / work-mode categories

The location distribution visual displays:

- Headquarters
- Remote

The visual shows approximately 16.72K employees (75.25%) for Headquarters and 5.5K employees (24.75%) for Remote. These are rounded display values from the dashboard screenshot.

## 6. Visual-to-field mapping

| Dashboard visual | Suggested field or measure |
|---|---|
| Total Employees card | Total Employees measure |
| Active Employees card | Active Employees measure |
| Terminated Employees card | Terminated Employees measure |
| Average Age card | Average Age measure |
| Hiring Trend Over Time line chart | HireDate and a hire-count measure |
| Employees by Department bar chart | Department and employee-count measure |
| Employee Distribution by Work Mode doughnut chart | Location and employee-count measure |

Update this document after checking the actual dataset columns, data types, relationships, and measures in Power BI.
