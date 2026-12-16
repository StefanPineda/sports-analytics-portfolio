# Fourth-Down Decision Chart (NFL)

Many coaching staffs still call fourth downs from charts built on convention rather than data. This analysis rebuilds a GO / FIELD GOAL / PUNT chart from four seasons of NFL play-by-play and measures what following an older, more conservative chart costs. **The rebuilt chart disagrees with the older one on about 1 in 3 fourth downs, and following the older chart costs roughly 10 to 18 expected points per season, about 0.3 to 0.5 wins.** That cost repeats every season, on decisions the staff fully controls.

![Fourth-down chart](outputs/fourth_down_chart.png)

## Why it matters
Fourth-down calls are one of the few in-game decisions that are made the same way every week and can be fixed with no roster change or spending. A one-page chart a head coach can use on game day is the deliverable.

## Data
- NFL play-by-play for the 2022 to 2025 seasons (regular season and playoffs), 155,579 plays, from [nflverse](https://github.com/nflverse/nflverse-data). Not redistributed here; see [`data/README.md`](data/README.md).
- 16,287 fourth-down runs, passes, field goals and punts are used. Kneel-downs are dropped.
- The older chart being replaced was built for this exercise and is not any real team's chart.

## Method
- **Objective:** expected points, not win probability. The chart has no score or clock axis, so it describes normal game situations. Late-game situations are handled as overrides.
- **Inputs:** fourth-down conversion rates by distance (3,349 attempts), field goal make rates by 5-yard distance (4,518 attempts), where opponents start after punts (8,649 punts), and the expected-points value of each yard line on first down.
- **Decision:** for every fourth down, the expected value of going for it, kicking and punting is computed, and each chart cell takes the option that wins on average.
- **Stress test:** teams mostly go for it when they like their chances, so observed conversion rates are probably a little high. Lowering every rate by 5 percentage points flips 9 cells. All 14 close calls are drawn with dashed boxes.
- **Cost of the older chart:** applied to 12,272 real fourth downs outside the final minutes of halves and overtime. The two charts disagree on 4,040 of them. The gain is divided by 128 team-seasons and converted to wins using the data's own points-to-win-probability rate.

## Key results
| Scenario | Expected points per season | Wins per season |
|---|---|---|
| League-average conversion rates, all cells | 17.9 | 0.50 |
| Conversion rates 5 points lower, confident cells only | 9.6 | 0.27 |

- 4th and 1 is GO in every cell the data covers, and 4th and 2 is GO from your own 10 to the opponent's 36.
- Long yardage barely changes: punt in your own half on 4th and 7 or more.

## Limitations
- Assumes league-average conversion. A team's own short-yardage offense may be better or worse.
- Excludes the last 5 minutes of the 4th quarter, the last 2 minutes of the first half and overtime.
- The points-to-wins rate is an average for close games before the 4th quarter.

## Reproduce
1. Build `data/nfl_pbp_2022_2025.csv` as described in [`data/README.md`](data/README.md).
2. Run `fourth_down_chart.ipynb` top to bottom. No random numbers are used.
3. Outputs in `outputs/`: the chart (PNG and PDF), conversion, field goal and punt tables, expected points by yard line, both charts as tables, every cell's decision values, and the cost table.

## AI use
The code was written with the help of Anthropic's Claude, which also explained each line and corrected its own error in how touchdowns and field goals were valued. I ran every step and checked the outputs as I went: conversion and make rates fall with distance, expected points rise toward the end zone, and the chart matches the decision table cell by cell. For this portfolio I re-ran the notebook from a clean start and confirmed every output table is unchanged.
