# Sports Analytics Portfolio

**Stefan Pineda** | MBA candidate, Fairfield University Dolan School of Business

Four decision-focused analyses across the NFL, MLB and the Premier League. Each one starts from a real decision a front office or coaching staff has to make, builds the evidence from public data in a reproducible Python notebook, and ends with a recommendation that states how far the evidence goes and where it stops.

## The pieces

| Piece | The decision | Method | What it found |
|---|---|---|---|
| [Fourth-down decision chart](fourth-down-decision-chart/) (NFL) | Go for it, kick, or punt on fourth down? | Expected points from four seasons of play-by-play, cell-by-cell comparison with an older chart, stress test on conversion rates | The rebuilt chart disagrees with the older one on about 1 in 3 fourth downs; following the older chart costs roughly 10 to 18 expected points (about 0.3 to 0.5 wins) per season |
| [Draft-pick trade value](draft-pick-trade-value/) (NFL) | Hold pick #15, trade down, or trade up? | Empirical pick-value curve from 16 finished draft classes, discounting of future picks, break-even analysis | Trading down gains about 7 units of career value over holding; trading up loses about 22; the traditional trade chart undervalues later picks |
| [Pitcher durability base rates](pitcher-durability-base-rates/) (MLB) | How much durability risk comes with a multi-year deal for a 31-year-old starter? | Comparison cohorts from MLB starter-seasons, sensitivity to the workload filter, survivorship check | Historically about 3 in 4 comparable starters held a rotation spot the next season, a rate that is probably optimistic and falls in the mid-thirties |
| [Premier League season simulation](premier-league-season-simulation/) (Soccer) | Where will a club finish, and how likely is the top four? | 10,000-season Monte Carlo simulation with Poisson goals, convergence and sensitivity checks | Manchester United's top-four chance in January 2019 was about 1 in 40, rising to as much as 2 in 5 only if recent form is treated as real |

## Running the notebooks

1. Python 3.10 or later. Install the dependencies with `pip install -r requirements.txt`.
2. Each folder has its own `data/README.md`. The Premier League data is included. For the other three, the README explains where the data comes from and the exact file the notebook expects.
3. Open the notebook in the piece's folder and run it top to bottom. Outputs are written to that folder's `outputs/`.

Every notebook was re-run from a clean start for this portfolio, and every table in `outputs/` matches what the code produces.

## Data and licensing

- **Premier League results:** from [footballcsv/england](https://github.com/footballcsv/england), dedicated to the public domain (CC0). Included.
- **NFL play-by-play and draft history:** from [nflverse](https://github.com/nflverse/nflverse-data). Not redistributed here; each folder explains how to rebuild the file.
- **MLB pitching seasons:** derived from the [Lahman Baseball Database](https://sabr.org/lahman-database/) (CC BY-SA 3.0). Not redistributed here; the folder explains how to rebuild it.
- **Hypothetical elements:** the pitcher being evaluated, the draft-day trade partners and the older fourth-down chart were built for these exercises and do not describe any real player, team or coach.

## How AI was used

The Python code in these notebooks was written with the help of Anthropic's Claude, which also explained each step as it was built. The questions, the analytical choices at each decision point and the final recommendations are mine. Each folder's README says what I checked and how.

## About this work

These pieces began as engagements in a graduate sports analytics course (DATA 6560, Fall 2026) and were revised for a general audience.
