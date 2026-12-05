# Boundary Pass Oxygen Inversions | Power BI

An interactive Power BI report exploring 332 modeled near-bottom dissolved oxygen inversion episodes in Boundary Pass, Salish Sea, from February through April 2016.

## Project question

How long did inversion episodes persist, how strong did they get, and what tidal conditions were present when they peaked?

A near-bottom oxygen inversion occurs when the deepest water contains more dissolved oxygen than the layers above it. This report uses episode summaries derived from hourly SalishSeaCast model output.

## Report preview

<!-- Upload a screenshot to the repository, then replace this comment with:
![Boundary Pass Oxygen Inversions report](episode-explorer.png)
-->

## What you can explore

- **Episode length distribution:** See how many episodes lasted for each number of consecutive hourly samples.
- **Peak strength vs. episode length:** Compare individual episodes in a scatterplot with fixed axis ranges across tide selections.
- **Tide filter:** Select spring, neap, or intermediate conditions at the episode peak to update the charts, summary cards, and detail table.
- **Episode details:** Inspect each episode’s start time, length, peak strength, and flow direction at its peak.

## Findings

- The median episode spanned **2 consecutive hourly samples**. The longest spanned **10**.
- At peak strength, **93 episodes** were classified as spring, **73** as neap, and **166** as intermediate.

The tide-class counts describe the episodes in this dataset. Estimating how likely an inversion was under each tide class would require the total modeled hours spent in each class, including hours without inversions.

## Tools and data

- **Tools:** Power BI Desktop, CSV
- **Data source:** SalishSeaCast model output for Boundary Pass
- **Report:** Episode Explorer
