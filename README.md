# DoorDash demand, revenue, and dasher allocation

Order and revenue analysis that locates peak demand, weak hours, and high-volume zip codes, then fits a baseline model of dasher earnings.

**My role:** Team project at Boston University. Team Dash-hounds: Atishay Jain, Lifu Li, Bei Su, Michael Webber, Saketh Bollina, Divyam Rana.

This repository holds the final presentation. The working notebooks and Tableau workbooks are not checked in, so the findings below are the figures printed on those slides and charts.

## Business problem

DoorDash operations, marketing, and dashers all feel the same peaks. The presentation frames three operating problems: delivery-time estimates that miss, dasher coverage that lags peak demand, and pricing that stays static when demand moves. The project goals are a clearer read on revenue drivers, demand by time and place, and dasher allocation, plus a first model of dasher earnings that can inform staffing and pricing.

## Data

- DoorDash order history: **197k** rows and **16** columns, covering time, store, order, and market fields.
- Source: [Kaggle, DoorDash ETA Prediction](https://www.kaggle.com/datasets/dharun4772/doordash-eta-prediction/data).
- The presentation notes that order zip codes were synthesized for the geographic views. Treat zip-level maps as a constructed view of the order file.
- One geospatial slide says the zip chart is filtered to 10 of 85 areas, drawn from 5,645 store locations.

The raw order file is not in this repository.

## Approach

The presentation lays out five steps: define the operating problem, prepare the order file, visualize demand and revenue in Tableau, fit a prediction model, and close with recommendations.

The prediction target is dasher earnings. The model is ordinary least squares with one-hot encoded fields. The slide names day of week, maximum item price, and total busy dashers as significant predictors. The earnings regression output in the deck reports **140,602** observations and an R-squared of **0.608**.

## Key findings

**Pizza, American, and Mexican are the revenue leaders on the category chart.** The treemap ranks pizza, American, and Mexican above the next group, which includes Italian, Japanese, Chinese, and dessert. The presentation also flags smaller categories, including catering and pasta, as room to expand.

**Friday evening is the revenue peak.** Friday 5–9 PM is labeled the golden hour, with peak revenue of **$88,108**. The hourly chart marks that Friday point at 88,108 and shows Saturday’s evening peak at 74,875. Across the week, 11 AM–2 PM is the second rush. Revenue drops after 10 PM. The 8–10 AM window is the climb into the late-morning rush.

**Weekends out-earn weekdays.** The weekday versus weekend chart reports a weekday average of **75,584** and a weekend average of **92,247**. The day-of-week bar chart shows Friday as the highest average-revenue day, with Saturday and Sunday also above the Monday–Thursday bars.

**Order volume concentrates in a handful of zip codes.** On the filtered zip chart, **90011** has **342** orders, the top bar. The next bars are 90044, then 90003, 90022, and 90001. The slide text names Baldwin Park at 342 orders and Los Angeles at approximately 300, and it groups East Los Angeles, Huntington Park, and Florence-Graham at 190–250 orders. The map view highlights South Los Angeles zip codes, including 90011, 90037, 90003, and 90044, as the darker high-order cluster.

**Dasher utilization is high in the top zip codes and lower at the bottom.** The utilization chart’s top zip codes are 90070, 90072, and 90081, near **95%**. Zip code **90054** is the lowest bar, near **75%**. The bottom five zip codes sit in a **75–85%** band. The speaker note puts the gap between the highest and lowest rates at about 20 percentage points.

**Dashers take a large share of order revenue, and earnings are partly predictable.** The revenue slide states that base pay, surge incentives, and tips come to about **36%** of revenue. The OLS model reports R-squared **60.8%** and mean squared error **29.83**. Day-of-week coefficients in the regression output are all negative relative to the omitted baseline, and maximum item price has the largest t-statistic among the listed predictors.

## Business recommendations

- Staff and promote Friday evening first, then the 11 AM–2 PM window. Those are the labeled peaks.
- Keep weekday operations on the steadier pattern, and put weekend campaigns where the average revenue is higher.
- Cover the high-order zip cluster in South Los Angeles before spreading dasher supply evenly across the map.
- Look at the low-utilization zip codes, including 90054, for a coverage or demand mismatch.
- Use late night as a partnership and promotion test with 24/7 stores, and keep dasher coverage in place if that test runs.
- Add surge pricing in the high-demand windows, and use off-peak discounts or loyalty points to fill the quieter hours.
- Expand the menu mix toward categories the deck names as growth bets, including sushi, Vietnamese, and breakfast, while protecting the pizza, American, and Mexican base.
- Use the earnings model as a staffing input. Day of week, item price, and busy-dasher counts are the predictors the deck calls out.

## Tools used

Tableau, Python, ordinary least squares regression. The presentation is the artifact stored in this repository.

## How to run

There is no notebook or script in this repository. Open the deck:

`Second Copy Final Presentation.pptx`

To rebuild the analysis, start from the [Kaggle DoorDash ETA dataset](https://www.kaggle.com/datasets/dharun4772/doordash-eta-prediction/data), recreate the time, category, zip, and utilization views, and refit the dasher-earnings regression described on the model slides. Zip codes in the original project were synthesized, so a rebuild should document that step.

## License

MIT. See `LICENSE`.
