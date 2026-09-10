# Employee Attendance Overview

Power BI report for exploring employee attendance, punctuality, and working-hour patterns across departments and branches.

## Project files

| File | Description |
| --- | --- |
| `HR analysis.pbix` | Power BI Desktop report |
| `Employee_Attendance_Dataset.xlsx` | Excel source data used by the report |

## Dataset

The workbook contains a single worksheet with 600 attendance records and the following columns:

| Column | Description |
| --- | --- |
| `Date` | Attendance date |
| `Employee ID` | Unique employee identifier |
| `Employee Name` | Employee name |
| `Department` | Employee department |
| `Branch` | Employee branch or location |
| `Check In` | Recorded check-in time |
| `Check Out` | Recorded check-out time |
| `Status` | Attendance status, such as `Present`, `Late`, `Leave`, or `Absent` |
| `Working Hours` | Total hours worked for the record |

## Opening the report

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Open `HR analysis.pbix`.
3. If Power BI prompts for a data-source path, select `Employee_Attendance_Dataset.xlsx` from this folder.
4. Select **Refresh** to reload the latest source data.

Keep the `.pbix` and `.xlsx` files together unless the data-source path is updated in Power BI.

## Typical analysis

The report can be used to:

- Monitor attendance status over time.
- Compare attendance patterns by department and branch.
- Identify late or absent employees.
- Review check-in and check-out times.
- Analyze working-hours trends.

Use the report's filters and slicers to narrow the analysis by date, employee, department, branch, or status.

## Updating the source data

To refresh the report with new records:

1. Open `Employee_Attendance_Dataset.xlsx`.
2. Add or update rows while preserving the existing column names and data types.
3. Save and close the workbook.
4. Open `HR analysis.pbix` and select **Refresh**.
5. Confirm that the refreshed visuals and filters include the new records.

Avoid changing column names without also updating the corresponding Power BI queries, relationships, or visuals.

## Notes

- This repository contains the report and sample source data; it does not include an automated data-ingestion or deployment pipeline.
- Treat employee names, identifiers, attendance times, and related attendance information as sensitive business data.
