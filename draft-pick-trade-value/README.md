# Draft-Pick Trade Value (NFL)

A contending team holds pick #15 with two offers on the table: trade down to #26 plus a future second-round pick, or trade up to #9 for #15, #79 and a future fourth. **On an empirical value curve built from 16 finished draft classes, trading down is worth about 7 more units of career value than holding the pick, and trading up costs about 22.** Both offers look roughly fair on the traditional Jimmy Johnson trade chart, which is the point: that chart undervalues later picks, so a team that prices off real outcomes can find value where its trade partner sees none.

![Pick value curve](outputs/pick_value_curve.png)

## Why it matters
Draft-day trades are made in minutes, usually on a chart built decades ago. A curve built from what picks actually produced shows where the conventional pricing creates an advantage or a trap.

## Data
- NFL draft classes 2000 to 2020 with each player's career outcome, from the [nflverse](https://github.com/nflverse/nflverse-data) `draft_picks` release, which mirrors Pro-Football-Reference. Not redistributed here; see [`data/README.md`](data/README.md).
- Value measure: Pro-Football-Reference Weighted Career Approximate Value (AV).
- Only the 16 classes from 2000 to 2015 are used (4,079 picks), because careers from 2016 onward are still in progress and would pull every pick's value down.
- The two trade partners and the future pick slots are hypothetical.

## Method
- Average career AV at each pick number, smoothed with an exponential decay curve: value = 50.89 × e^(−0.0162 × pick) + 5.50.
- Future picks are discounted 50%, the top of the usual 30 to 50% range, because a contending team with a two-to-three-year window values present production more.
- Break-even and sensitivity: discount rates from 0 to 100%, four possible slots for the future second, and two other curve shapes (a power curve and a 9-pick rolling average).

## Key results
| Option | Value received | Value given | Net vs. holding |
|---|---|---|---|
| Hold #15 | 45.4 | 0 | 0 |
| Trade down (#26 + future 2nd, about #55) | 52.0 | 45.4 | +6.6 |
| Trade up (#9) | 49.5 | 71.7 | −22.2 |

- Trading down stops beating holding only if the future second is discounted by more than 75% (exponential curve), 67% (power curve) or 63% (rolling average).
- Wherever the future second lands in round two, trading down still wins: +11.1 at #33, +5.2 at #64.
- Trading up loses under every curve and every discount rate, even if the future fourth were worth nothing (−15.5).
- The Jimmy Johnson chart rates #79 at 19% of #15; the outcome curve says 43%.

## Limitations
- Career AV covers a whole career, often 10 or more years, while a contender's window is two to three. A first-four-years measure would fit better but is not in this data.
- AV overrates skill positions relative to linemen and defensive backs.
- Positional need can justify a different choice than the value math, for example if a player at a position of need will not last to the later pick.

## Reproduce
1. Place `historical_draft_outcomes.csv` in `data/` as described in [`data/README.md`](data/README.md).
2. Run `draft_trade_value.ipynb` top to bottom. No random numbers are used.
3. Outputs in `outputs/`: the value curve (CSV and chart), the trade comparison, discount, slot and curve sensitivity tables, the discount chart, and the comparison with the traditional chart.

## AI use
The code was written with the help of Anthropic's Claude, which explained each line as it was built. The recommendation to trade down was my call. I checked that the curve tracks the raw averages at every pick involved, that value falls as pick number rises, and that the saved tables match the notebook. For this portfolio I re-ran the notebook from a clean start and confirmed the results are unchanged.
