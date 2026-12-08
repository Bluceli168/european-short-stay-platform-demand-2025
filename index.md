# European Short-Stay Platform Demand in 2025

## Original visualisation and data

For my Makeover Monday project, I redesigned Eurostat’s regional map of short-stay accommodation booked through online platforms in October–December 2025. The map shows where guest nights were concentrated during that quarter. I extended the analysis to all 12 months of 2025 so readers can compare full-year and fourth quarters rankings.

- [Makeover Monday challenge and workbook](https://makeovermonday.vercel.app/dataset/tourism-nights-booked-through-platforms)
- [Eurostat original article and interactive Q4 map](https://ec.europa.eu/eurostat/web/products-eurostat-news/w/ddn-20260702-1)
- [Eurostat regional monthly source dataset (tour_ce_omn12)](https://ec.europa.eu/eurostat/databrowser/view/tour_ce_omn12/default/table)

## Data limitations and potential bias

**Collection.** Eurostat’s 2025 data only cover data from online Airbnb, Booking and Expedia. Direct bookings(such as calls) and bookings through other platforms fall outside that coverage.

**Processing.** The official export contained EU, national and regional records. Some records shared the same name and values across geographic levels. I used geographic codes(valid 4 digit after trim)  to select a consistent regional level, excluded special reporting aggregates and retained 258 regions with complete monthly data. I didn’t replace missing values with zero and checked that the sum of the 12 monthly values matched the annual total for each included region.

**Of the 258 regions included in the dashboard, 14 are outside the EU, in Norway, Switzerland and Liechtenstein. Together, they accounted for about 4.49 million guest nights in the first quarter of 2025.** This wider geographic coverage explains why the combined Q1 2025 total for the dashboard regions is about **135.99 million**, compared with **131.49 million** for the EU aggregate in original  workbook blog.

I used the EU aggregate when checking the article’s EU-wide figures

I then use the regional records when checking the article’s Q4 map.

**Interpretation.** Guest nights are the total number of nights everyone stayed. Each person counts as one guest night for each night they stay.

## Questions the dashboard answers

1. Which regions recorded the most guest nights in 2025, and how do their ranks change in October–December?
2. When did the selected region reach its highest and lowest monthly guest-night totals?
3. Among the 10 regions with the most annual guest nights, which had the most concentrated seasonal patterns?

## Dashboard

plskd

![Dashboard](./2025-European-Short-Stay-Dashboard.webp)

for above dashboard kindly link to my below Tableau account :

<https://public.tableau.com/app/profile/bluce.li8807/viz/2025Eushort-stayanalysis/Dashboard1?publish=yes>

## Findings and design rationale

Andalucía led the 258 included regions in both periods, with **50.3 million** guest nights across 2025 and **9.9 million** in Q4. Canarias moved from **4th for the full year to 2nd in Q4**. Jadranska Hrvatska moved from **2nd to 28th**, with about **59%** of its annual guest nights occurring in July and August.

**Chart choice.** The original map shows where Q4 demand was concentrated. In the dashboard, sorted horizontal bars let readers easier to compare guest-night totals. The line chart shows the selected region’s month-by-month pattern. The heatmap uses each month’s share of its region’s annual total, helping readers compare seasonality across regions of different sizes.

- **Interaction.** The Ranking Period(filter) switches the ranking between the full year and Q4 in 2025. Clicking a region’s bar updates the line chart to show its full January–December trend. The heatmap keeps the same Top10 regions(Guest nights) so readers can compare their seasonal patterns while exploring interested regions.
- **Alignment and layout.** I placed the ranking and monthly trend side by side so readers can move directly from comparing regions to examining one region in detail. The heatmap spans the section below, with all 12 months aligned in chronological order so readers can compare the same month across regions.
- **Annotations.** An instruction under the title explains how to switch periods and select a region. The heatmap note highlights the concentration of summer stays in Jadranska Hrvatska and explains the 8.33% (even-month benchmark) color midpoint, which represents the share each month would have if guest nights were spread evenly through the year.
