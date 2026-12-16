# Data: NFL draft outcomes, 2000–2020

The notebook expects one file here: **`historical_draft_outcomes.csv`**. It is not included in this repository.

## Source
The [nflverse/nflverse-data](https://github.com/nflverse/nflverse-data) `draft_picks` release, which mirrors Pro-Football-Reference draft data. The extract used here was downloaded on August 25, 2026. The underlying values come from Pro-Football-Reference, so check its terms before redistributing.

## Columns the notebook expects
| Column | Meaning |
|---|---|
| `season` | draft year |
| `round` | draft round |
| `pick` | overall pick number |
| `team` | drafting team |
| `player_name` | player drafted |
| `position` | primary position |
| `college` | college attended |
| `career_seasons_started` | seasons as a primary starter |
| `weighted_career_av` | Pro-Football-Reference Weighted Career Approximate Value (the value measure) |
| `career_games` | career games played |
| `career_probowls` | Pro Bowl selections |
| `career_allpro_selections` | first-team All-Pro selections |
| `last_season_played` | final NFL season, if the career has ended |
| `career_maturity` | `mature` for 2000–2015 classes, `partial` for 2016–2020 |

5,350 rows (21 classes). The notebook uses the 4,079 `mature` rows. Lines starting with `#` are treated as comments.
