# HR Attrition & Retention Analysis (Power BI)

![Workforce Retention Dashboard](dashboard_overview.png)

## Business Question
Where is attrition concentrated across tenure, overtime, pay and satisfaction, and where should HR act first?

This project analyzes **5,000 employee records** using **Power BI**, **Power Query** and **DAX**. Overall attrition is **19.9%** (995 of 5,000 employees).

## Key Findings
| Finding | Result |
|---|---|
| Early tenure | Employees with under 1 year at the company left at **28.1%** (292 employees), versus 18.3% to 21.2% in every other tenure band |
| Overtime | **25.4%** attrition for employees working overtime (1,427) versus **17.7%** for those who do not (3,573) |
| Entry salary band | The under-50K band had the highest attrition by salary, **22.2%** (942 employees). The other bands range from 18.3% to 20.1% |
| Job satisfaction | Employees rated Dissatisfied or Very Dissatisfied left at about **25% to 26%**, versus 15.5% to 16.6% for Neutral, Satisfied and Very Satisfied |

Department and work mode showed smaller differences (department range 17.3% to 21.9%), so I treated tenure, overtime and satisfaction as the main drivers.

## Recommendations
1. Strengthen the first-year experience (structured onboarding, 30/60/90-day check-ins), since under-1-year staff leave at the highest rate.
2. Review overtime load. Attrition is about 7.7 percentage points higher for overtime staff.
3. Add a satisfaction pulse check and follow up quickly on low scores, because they are the strongest warning signal in this data.

## Tech Stack and Method
* **Business Intelligence:** Microsoft Power BI Desktop
* **Data Transformation:** Power Query (column profiling, type fixes, shaping)
* **Modeling:** Fact and dimension star schema with a date table (`date_table.csv`)
* **Analytics:** DAX measures

## Key DAX Measures

### Attrition Rate
```dax
Attrition Rate =
DIVIDE(
    CALCULATE(COUNTROWS('employee_workforce_retention_5000'), 'employee_workforce_retention_5000'[Attrition] = "Yes"),
    COUNTROWS('employee_workforce_retention_5000'),
    0
)
```

### Overtime Attrition %
```dax
Overtime Attrition % =
DIVIDE(
    CALCULATE(COUNTROWS('employee_workforce_retention_5000'), 'employee_workforce_retention_5000'[Attrition] = "Yes", 'employee_workforce_retention_5000'[Overtime] = "Yes"),
    CALCULATE(COUNTROWS('employee_workforce_retention_5000'), 'employee_workforce_retention_5000'[Overtime] = "Yes"),
    0
)
```

### Median Tenure
```dax
Median Tenure = MEDIAN('employee_workforce_retention_5000'[Years_At_Company])
```
Median tenure in this dataset is 7.7 years.

## Data Notes and Limitations
* The dataset has no field separating voluntary from involuntary exits, so all figures are overall attrition.
* `Business_Travel` is blank for 2,769 records and was not used in the analysis.
* This is a snapshot, not a time series, so the results show association, not cause. Overtime and satisfaction may both reflect other factors.
* No duplicate employee IDs were found.

## Repository Contents
```text
├── employee_workforce_retention_5000.csv   # 5,000-record HR dataset
├── date_table.csv                          # Date dimension for time-intelligence DAX
├── dashboard_overview.png                  # Dashboard preview
└── README.md                               # Project documentation
```
