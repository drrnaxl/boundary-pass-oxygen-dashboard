# Boundary Pass Oxygen Inversions | Power BI

An interactive Power BI report exploring 332 modeled near-bottom dissolved oxygen inversion episodes in Boundary Pass, Salish Sea, from February through April 2016.

## Research Context
This Power BI report grew out of my UBC co-op research on why near-bottom dissolved oxygen inversions were unusually frequent at Boundary Pass in early 2016. The study compared hourly SalishSeaCast model output for February through April across 2013–2022. The dashboard focuses on 332 modeled episodes from 2016 and lets readers explore their length, peak strength, and tidal conditions.

## Project question

How long did inversion episodes persist, how strong did they get, and what tidal conditions were present when they peaked?

A near-bottom oxygen inversion occurs when the deepest water contains more dissolved oxygen than the layers above it. This report uses episode summaries derived from hourly SalishSeaCast model output.

## Report preview

![Boundary Pass Oxygen Inversions report](episode-explorer.png)

- **Report:** [Download the Episode Explorer (.pbix)](Boundary_Pass_Oxygen_Inversions.pbix) and open it in Power BI Desktop.

## What you can explore

- **Episode length distribution:** See how many episodes lasted for each number of consecutive hourly samples.
- **Peak strength vs. episode length:** Compare individual episodes in a scatterplot with fixed axis ranges across tide selections.
- **Tide filter:** Select spring, neap, or intermediate conditions at the episode peak to update the charts, summary cards, and detail table.
- **Episode details:** Inspect each episode’s start time, length, peak strength, and flow direction at its peak.

## Findings

- The median episode spanned **2 consecutive hourly samples**. The longest spanned **10**.
- Of the 332 episodes, 93 peaked during spring tides, 73 during neap tides, and 166 during intermediate conditions.

The tide-class counts describe the episodes in this dataset. Estimating how likely an inversion was under each tide class would require the total modeled hours spent in each class, including hours without inversions.

## Three-hour inversion forecast

I compared five models for predicting whether a near-bottom oxygen inversion
would start within the next three hours at Boundary Pass. I trained and tuned
the models on hourly SalishSeaCast output from February–April 2013–2019 and
tested them separately on 2020, 2021, and 2022.

In the random forest ablation, adding currents and sea surface height raised
mean average precision from **0.445 to 0.685**. Adding salinity brought it to
**0.695**. Each test year received equal weight.

![Power BI model comparison and random forest ablation](./forecast-performance.png)

## Tools and data

- **Tools:** Power BI Desktop, CSV
- **Data source:** SalishSeaCast model output for Boundary Pass
- **Reports:** Episode Explorer and Forecast Performance
