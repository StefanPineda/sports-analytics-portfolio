# Data: NFL play-by-play, 2022–2025

The notebook expects one file here: **`nfl_pbp_2022_2025.csv`**. It is not included in this repository.

## Source
[nflverse/nflverse-data](https://github.com/nflverse/nflverse-data) play-by-play releases for the 2022, 2023, 2024 and 2025 seasons (season = the year the season started), regular season and playoffs. The extract used for this analysis was frozen on August 25, 2026. Check nflverse's current terms before redistributing.

## How to rebuild it
1. Load the four seasons of play-by-play from nflverse (for example with the `nflreadpy` Python package or the `nflreadr` R package).
2. Keep plays with valid expected points (`ep`) and win probability (`wp`) values.
3. Keep the 48 columns below and save as CSV. Lines starting with `#` are treated as comments.

The frozen extract has 155,579 rows. A rebuilt file may differ slightly if nflverse has corrected plays since then.

## Columns
`season, game_id, play_id, week, game_date, home_team, away_team, posteam, defteam, qtr, time, game_seconds_remaining, quarter_seconds_remaining, down, ydstogo, yardline_100, posteam_type, posteam_score, defteam_score, score_differential, posteam_timeouts_remaining, defteam_timeouts_remaining, play_type, desc, yards_gained, fourth_down_converted, fourth_down_failed, field_goal_attempt, field_goal_result, kick_distance, punt_attempt, punt_downed, punt_out_of_bounds, touchback, touchdown, safety, return_touchdown, interception, fumble, fumble_lost, ep, epa, wp, wpa, pass_attempt, rush_attempt, sack, return_yards`

Key fields: `down`, `ydstogo` (yards to go), `yardline_100` (yards from the opponent's end zone), `play_type` (`run`, `pass`, `field_goal`, `punt`, `qb_kneel`, ...), `ep` (expected points before the play), `wp` / `wpa` (win probability and win probability added).
