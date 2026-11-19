# Support Operations Intelligence Dashboard

A Power BI portfolio project exploring support-ticket volume, service-level performance, repeat contacts, and resolution effort across teams, priorities, and issue categories.

> **Data note:** This project uses a fully synthetic dataset of 1,000 fictional support tickets. The findings below describe this practice dataset only; they are not claims about a real support organization.

## Project objective

Use operational data to help a support manager identify where service performance merits further investigation. The report explores:

- How ticket volume and SLA performance change over time
- How breach and reopen rates vary by team and priority
- Which issue categories have longer resolution times or higher breach rates
- How total resolution effort is distributed across teams

## Project files

- `Demo Project 1.pbix` — Power BI report
- `support_tickets_synthetic.xlsx` — Excel version of the raw dataset
- `support_tickets_synthetic.csv` — CSV version of the raw dataset
- `README_support_tickets.md` — dataset guide and field descriptions

Open the `.pbix` file in Power BI Desktop to explore the report. The Excel and CSV files contain the raw ticket records; the issue-category field is created in the report with keyword-based rules.

## Dataset

The dataset contains 1,000 resolved tickets dated in 2025. Each row represents one fictional ticket. The raw fields include:

- Ticket ID and created/resolved timestamps
- Issue description, team, priority, and channel
- Resolution hours and SLA target hours
- SLA breach status and reopen status

The dataset includes four support teams: Account Support, Billing Support, General Support, and Technical Support. Priorities are Low, Normal, High, and Urgent.

## KPI definitions

| KPI | Definition |
|---|---|
| Tickets received | Count of tickets in the selected period or group |
| Breached tickets | Count of tickets where resolution time exceeded the SLA target |
| SLA breach rate | Breached tickets divided by tickets with an SLA outcome |
| SLA attainment rate | Tickets meeting the SLA target divided by tickets with an SLA outcome; in this dataset, 100% minus the breach rate |
| Reopen rate | Reopened tickets divided by tickets in the selected group |
| Median resolution hours | Median elapsed time from ticket creation to resolution |
| Total resolution hours | Sum of elapsed resolution hours across the selected tickets |

Monthly ticket volume is grouped by `created_at`. Resolution hours are elapsed hours, including nights and weekends. All tickets in the dataset are resolved, so the report does not measure open backlog or waiting time for unresolved tickets.

## Selected findings

- **1,000 tickets** are included. January had the highest monthly ticket volume (**98**); October had **94** tickets.
- The overall SLA breach rate was **39.80%** (**398 of 1,000**). October had the highest monthly rate at **50.00%** (**47 of 94**).
- General Support had the highest breached-ticket count (**134**) and the highest annual total resolution time (**8,385 hours**, approximately).
- Technical Support had the highest team SLA breach rate (**70.39%**) and reopen rate (**18.44%**).
- Account Support had the highest team SLA attainment (**77.44%**) and lowest reopen rate (**9.76%**).
- Billing Support handled the most tickets (**336 of 1,000**) and had an SLA attainment rate of **69.94%**.
- Within General Support, Delivery tickets had a **60.61%** breach rate and **28.13** median resolution hours; Product Question tickets had an **11.38%** breach rate and **7.87** median resolution hours.

These are descriptive results from the synthetic data. They do not establish why the observed differences occurred.

## Approach

1. Loaded and reviewed the raw ticket records.
2. Created issue categories from ticket descriptions using keyword-based rules in Power Query.
3. Defined operational measures for ticket volume, SLA outcomes, reopen rate, and resolution time.
4. Built Power BI visuals to compare performance by month, team, priority, and issue category.
5. Reviewed counts alongside rates to keep group size visible when interpreting percentages.

## Limitations

- The records and SLA targets are synthetic and intended for practice.
- The dataset has no agent count, staffing hours, shift schedule, or capacity data; workload per agent and staffing adequacy cannot be assessed.
- Every ticket is resolved; backlog and unresolved-ticket age cannot be analyzed.
- Issue categories are assigned by keyword rules. Review ambiguous descriptions before treating a category as definitive.
- Issue categories largely align with teams in this generated dataset, so team performance cannot be cleanly separated from issue-type mix.
- Some priority/team groups have small ticket counts. Interpret their rates with the sample size in view.

## Tools

- Microsoft Power BI Desktop
- Microsoft Excel
- Power Query
- DAX

