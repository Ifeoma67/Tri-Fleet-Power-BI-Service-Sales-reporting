# Tri-Fleet Industries | Sales Analytics and Power BI Service

I built a Power BI report to analyse vehicle sales by product line, customer, country and time. I then published it to Power BI Service, configured territory-based row-level security (RLS) and verified which records each role could see.

![Tri-Fleet Power BI dashboard showing $10.03M in recorded sales, 99,067 units ordered, product and customer rankings, sales by country and a monthly trend](tri-fleet-dashboard.png)

## Dashboard walkthrough

- **Sales and volume cards** show total recorded sales and quantity ordered.
- **Product-line slicer** supports exploration across seven vehicle categories.
- **Product and customer rankings** show the leading vehicle lines and the top ten customer accounts by recorded sales.
- **Country map and sales trend** show geographic concentration and changes over time.

## Key findings

| Metric | Result |
|---|---:|
| Recorded sales | $10,032,628.85 |
| Distinct orders | 307 |
| Units ordered | 99,067 |
| Classic Cars share of sales | 39.1% |
| USA share of sales | 36.2% |

Classic Cars and the USA were the leading product line and market respectively. These findings gave stakeholders a starting point for reviewing product and market concentration.

## Power BI Service deployment

I completed all six deployment actions from the case study.

1. Defined territory-based RLS roles in the model.
2. Created a dedicated workspace for team collaboration.
3. Published the report to Power BI Service.
4. Assigned territory managers to their roles and tested record visibility from the perspective of each role.
5. Configured a Power BI app and set stakeholder permissions for distribution.
6. Created a scorecard to track performance against a $15M annual sales goal.

The app provides the route to the report. RLS controls which sales records assigned territory managers can see.

## Data and interpretation

Source: Tri-Fleet case-study workbook, January 2003 to May 2005. Recorded sales sum the source sales field across all order statuses, including cancelled orders. For scorecard comparisons, use a matching annual period and define which order statuses qualify. The dashboard preview displays customer business names. Review whether the supplied case-study image can be shared as-is before publishing it publicly.

**Author:** Ifeoma Chinyere Edeh | MSc Data Science
