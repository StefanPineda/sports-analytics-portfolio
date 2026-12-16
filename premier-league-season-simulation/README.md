# Premier League Season Simulation: Manchester United, 2018–19

Halfway through the 2018–19 season, Manchester United sat 6th, six points off the top four. How likely was a Champions League place? **Across 10,000 simulated finishes to the season, United reached the top four only about 1 in 40 times (2.6%), finished 6th in 69% of simulations, and were never relegated.** The answer depends heavily on one assumption: if United's recent form is treated as their true strength, the top-four chance rises to between about 1 in 5 and 2 in 5.

![United's finishing positions](outputs/utd_finish_distribution.png)

## Why it matters
Clubs plan budgets, transfer windows and messaging around where they expect to finish. A probability distribution says how much to plan around the likely case and how much the long shot is worth.

## Data
- Every Premier League result through January 2, 2019 (209 matches) and the 171 fixtures still to play, from [footballcsv/england](https://github.com/footballcsv/england), dedicated to the public domain (CC0). Included in [`data/`](data/).
- No outside data (injuries, transfers, betting odds) is used.

## Method
- **Team strength:** each club's goals scored and conceded per match relative to the league average. Home teams scored 53.3% of goals, so home sides get a 1.066 multiplier and away sides 0.934.
- **Simulation:** every remaining match is played with independent Poisson goals. Real results stay fixed; the final table uses Premier League tie-breakers.
- **Size:** 10,000 seasons, seed 2019. Doubling to 20,000 moves United's top-four chance by less than 0.01 points, and the margin of simulation error is about ±0.3 points.
- **Sensitivity:** one assumption changed at a time with the same seed.

## Key results
| Scenario | Top-four chance |
|---|---|
| Baseline (full-season strength) | 2.6% |
| Home advantage removed or changed by 10% | 2.5% to 2.9% |
| All clubs pulled 25% or 50% toward average | 5.2% to 8.6% |
| Strength from the last 8, 10 or 12 matches only | 18.7% to 38.7% |
| Half full season, half last 10 matches | 11.2% |

- United project to a median of 66 points (58 to 74 in 9 of 10 simulations), while 4th place usually takes about 78.
- United's results against the top five matched what the model expected, so no special adjustment was made for those fixtures.
- The large swing from recent form, and how much it depends on how many matches are counted, suggests recent form is a noisy signal, so the full season stays the base case.

## Limitations
- Strength is fixed for the rest of the season: no injuries, managerial changes or January signings.
- Clubs are judged on 20 or 21 matches, and the match model slightly underestimates draws.

## Reproduce
1. The two data files are already in `data/`.
2. Run `season_simulation.ipynb` top to bottom. With seed 2019, every run reproduces these numbers.
3. Outputs in `outputs/`: United's summary, every club's finishing probabilities, the convergence check (CSV and chart), the sensitivity table and the finishing-position chart.

## AI use
The code was written with the help of Anthropic's Claude, which explained each simulation step. Checking United's results against the top five was my idea. I verified that the rebuilt table matches the real standings, that every row and column of the probability table sums to 1, and that all 380 matches are accounted for. For this portfolio I re-ran the notebook from a clean start and confirmed every output table is unchanged.
