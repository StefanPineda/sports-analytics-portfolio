# Starting-Pitcher Durability: Base Rates, Not Predictions (MLB)

A club is weighing a multi-year extension for a 31-year-old starter coming off 217⅔ innings. Nobody can say whether this pitcher will get hurt. What the data can say is how comparable pitchers have historically held up. **Across the cohorts that match his age and workload, roughly 72 to 78 percent of comparable starters threw 150 or more innings the following season, and roughly 60 to 65 percent reached 180.** Those rates are probably optimistic, because the heaviest-workload cohorts are filtered toward arms that had already stayed healthy, and they fall as pitchers move into their mid-thirties, which is where a multi-year deal takes them.

![Cohort availability rates](outputs/cohort_rates.png)

## Why it matters
Long contracts for pitchers in their thirties carry the biggest durability risk a front office takes on. Base rates frame that risk honestly and point to contract structure (guaranteed money early, options or vesting later) rather than a yes-or-no on the player.

## Data
- 3,460 real MLB starter-seasons (20+ starts, ages 22 to 40, 1990 to 2019) with prior-season and next-season workload, derived from the [Lahman Baseball Database](https://sabr.org/lahman-database/) (CC BY-SA 3.0). Not redistributed here; see [`data/README.md`](data/README.md).
- The pitcher being evaluated, "Marcus Steele," is a fictional composite built for this exercise.
- Cleaning: 106 pitchers who missed the next season entirely had blank next-season innings; they are counted as 0, not dropped. Seasons distorted by the 1994 strike (1993 and 1994 rows) and the 60-game 2020 season (2019 rows) are removed, leaving 3,162 seasons.

## Method
- **Outcome:** available = 150 or more innings the next season (a rotation spot for most of the year), with 180 innings as a stricter check.
- **Cohorts,** each matching the subject more closely:

| Cohort | Criteria | n | 150+ IP next season | 180+ IP next season |
|---|---|---|---|---|
| A | Age 29–33, any workload | 995 | 58.8% | 41.7% |
| B | Age 29–33, 198–238 IP | 338 | 74.3% | 62.1% |
| C | Age 29–33, 190+ IP two years running | 267 | 76.4% | 64.0% |

- **Sensitivity:** the workload filter moves the rate most. Holding age at 29 to 33 and raising the minimum innings from 150 to 220 lifts the rate from 64.2% (n = 815) to 84.4% (n = 128), so the best-looking numbers rest on the fewest pitchers.
- **Survivorship:** at the subject's workload, the 31 to 33 age band has the lowest rate of five bands (71.5%, n = 200). Pitchers 37 to 40 look healthier (79.5%), but that is 44 seasons from the rare arms still throwing 200 innings at that age.

## What this does not address
It does not assess any pitcher's health, mechanics or injury history. The data cannot tell an injury from a retirement or a demotion, so a missed season measures workload, not health. Those judgments belong to a club's medical staff.

## Reproduce
1. Place `pitcher_comparable_seasons.csv` and `subject_pitcher_history.csv` in `data/` as described in [`data/README.md`](data/README.md).
2. Run `pitcher_base_rates.ipynb` top to bottom. No random numbers are used.
3. Outputs in `outputs/`: the cohort table, the workload sensitivity table, the age-band table and the chart.

## AI use
The code was written with the help of Anthropic's Claude, which explained each line and flagged the blank next-season values and the shortened seasons. I chose the availability definition and checked every output against expected values before moving on. For this portfolio I re-ran the notebook from a clean start and confirmed the tables are unchanged.
