# Data: MLB starter-seasons and the subject pitcher

The notebook expects two files here. Neither is included in this repository.

## `pitcher_comparable_seasons.csv`
Real MLB starter-seasons derived from the [Lahman Baseball Database](https://sabr.org/lahman-database/) (Pitching and People tables, loaded from [cdalzell/Lahman](https://github.com/cdalzell/Lahman), accessed August 25, 2026). The Lahman database is licensed CC BY-SA 3.0; any rebuilt copy should credit it and carry the same license.

To rebuild it: take every pitcher-season from 1990 onward with 20 or more games started and an age of 22 to 40, then attach each pitcher's totals from the season before and the season after. 3,460 rows.

| Column | Meaning |
|---|---|
| `playerID`, `pitcher_name`, `yearID`, `age` | who and when |
| `IP`, `GS`, `G`, `BFP`, `W`, `L`, `SO`, `BB`, `HR`, `ERA`, `stints` | that season's line (IP as true decimals) |
| `IP_prior`, `GS_prior`, `BFP_prior` | the season before (blank if no MLB season) |
| `IP_next`, `GS_next`, `G_next`, `BFP_next` | the season after (blank or 0 if the pitcher did not pitch) |
| `next_season_status` | `played_mlb`, `gap_year` (missed the next season but returned later) or `no_mlb_return` |

## `subject_pitcher_history.csv`
Six seasons (2020 to 2025) for "Marcus Steele," a fictional composite pitcher created for this exercise. Columns: `playerID, pitcher_name, fictional_composite, yearID, age, GS, IP, BFP, ERA, SO, BB`. Innings are in baseball notation (217.2 means 217⅔); the notebook converts them.

Lines starting with `#` in either file are treated as comments.
