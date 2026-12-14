# Support Operations Performance & SLA Analysis

A Power BI portfolio project that examines support ticket volume, SLA performance, resolution time, and reopen rates. The report is designed to help a support manager identify where to investigate service risk and what operational measures to monitor.

> **Data note:** The ticket data is synthetic. The results below are illustrative portfolio findings, not measured outcomes from a live support operation.

## Business question

Where are SLA breaches concentrated, and which teams or ticket priorities should support leaders investigate first?

## Dashboard overview

The report contains four pages:

1. **Overview** — ticket volume, breached-ticket counts, monthly SLA breach rates, and team comparisons.
2. **Resolution** — average resolution hours by team and monthly median resolution hours.
3. **Reopens & SLA** — reopen rates by team, SLA attainment by team and priority, and urgent-ticket volume.
4. **Team & Priority Detail** — team and issue-category detail, with SLA breach comparisons by priority and team.

## Key findings

- **Overall SLA breach rate:** 39.80% across 1,000 tickets (398 breaches).
- **Technical Support has the highest team breach rate:** 70.39% (126 of 179 tickets). It also has the highest reopen rate at 18.44%.
- **Urgent tickets have very low SLA attainment:** 6.52% across 46 tickets. This is a small subgroup, so it should be interpreted with that context.
- **Account Support has the lowest overall breach rate:** 22.56% across 164 tickets. Its lower volume and the mix of ticket priorities should be considered before using it as a direct benchmark for other teams.
- **Resolution time varies by team:** the dashboard shows the highest average for Technical Support at 39.01 hours. Monthly median resolution time peaks in April at 21.6 hours.
- **Low-priority breach rates are close for Account and Billing Support:** Account Support is 6.06% (2 of 33); Billing Support is 6.15% (4 of 65).

## Decision supported

Investigate Technical Support’s high SLA breach rate (70.39%) and reopen rate (18.44%), and review urgent-ticket routing. Urgent-ticket SLA attainment is 6.52% across 46 tickets. Validate the drivers against ticket mix and staffing before changing resources

## Tools

- Microsoft Power BI Desktop

## Open the report

1. Download the `.pbix` file from this repository.
2. Open it in Microsoft Power BI Desktop.
3. Start with **Overview**, then use the report tabs to review resolution, SLA, reopen, team, and priority detail.

## Limitations

- The data is synthetic; findings do not establish actual business impact.
- Team-level results show where performance differs, but do not explain why. Ticket complexity, priority mix, staffing, and coverage may affect comparisons.


