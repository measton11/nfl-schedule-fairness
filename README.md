# NFL Schedule Fairness: Does When and Where You Play Actually Matter?

ISA 401 Final Project, Fall 2026, Team 19, Section A

## Submission

| Item | Link |
|---|---|
| Dashboard (Tableau Public or Power BI) | [NFL Schedule Story](https://public.tableau.com/app/profile/matt.easton3754/viz/NFLScheduleFairness/NFLScheduleStory) |
| Recorded technical presentation (YouTube, unlisted) | [Video](https://youtu.be/j6XOe7740lo) |
| This repository | [measton11/nfl-schedule-fairness](https://github.com/measton11/nfl-schedule-fairness) |

## Team

| Member | What I built | Portfolio project entry |
|---|---|---|
| Matt Easton (solo) | Everything: API pulls, web scraping, cleaning, merge, validation, and the Tableau Story | https://measton11.github.io/portfolio/#nfl-schedule-fairness |

## The Question

Most NFL "toughest schedule" rankings focus on *who* a team plays. This project looks at the other half: *when and where* a team plays (travel distance, rest compared to the opponent, short weeks, early "body clock" kickoffs, and late-season cold-weather trips), and asks whether those differences actually affect results.

It matters because the media ranks schedule difficulty every May while the NFL says these differences don't affect outcomes. Instead of analyzing an existing dataset, this project builds a game-level dataset from scratch for every regular-season game from 2015 to 2026, combining game results, stadium locations, and game-day weather.

## Data Sources

At least three real-world sources, collected with at least two methods (web scraping, API,
LLM extraction from text).

| Source | Link | Method | One row is | Code |
|---|---|---|---|---|
| ESPN scoreboard | https://site.api.espn.com/apis/site/v2/sports/football/nfl/scoreboard | API | one regular-season game | `markdowns/01_acquire.Rmd` |
| Wikipedia (stadium coordinates) | https://en.wikipedia.org/w/api.php | API | one stadium (venue) | `markdowns/01_acquire.Rmd` |
| Wikipedia (current NFL stadiums list) | https://en.wikipedia.org/wiki/List_of_current_National_Football_League_stadiums | Web scraping (rvest) | one current stadium | `markdowns/01_acquire.Rmd` |
| Open-Meteo historical weather | https://archive-api.open-meteo.com/v1/archive | API | one stadium on one game date | `markdowns/01_acquire.Rmd` |

Pro-Football-Reference was tried first but returned HTTP 403, so team records are calculated from ESPN scores instead.

## Pipeline

| Step | File | What it does |
|---|---|---|
| 1. Acquire | `markdowns/01_acquire.Rmd` | Pulls every regular-season game 2015–2026 from the ESPN API (3,169 games), stadium coordinates from the Wikipedia API (53 venues), roof type and capacity by scraping Wikipedia (30 stadiums), and daily weather from Open-Meteo (3,070 game-days). Saves raw files. |
| 2. Clean and transform | `markdowns/02_clean.Rmd` | Removes duplicate postponed games (3,168 games), converts kickoffs from UTC to Eastern time, recodes relocated teams (STL/SD/OAK), flags international games, fixes the Madrid and Munich coordinates, joins renamed stadiums by Wikipedia page title, and standardizes roof type. |
| 3. Merge | `markdowns/03_merge.Rmd` | Joins games to stadiums (by venue) and weather (by venue and date), reshapes to one row per team per game (6,336 rows), assigns each team-season a home base, and calculates travel miles, time zones crossed, body-clock hour, rest days, rest vs. opponent, short weeks, byes, and weather flags. |
| 4. Validate and summarize | `markdowns/04_validate.Rmd` | Runs 15 validation rules, documents upstream source issues, produces descriptive summaries and charts, and builds a team-season summary with a schedule difficulty score (384 team-seasons). |

Raw files go in `data/raw/`; the cleaned and merged files go in `data/processed/`.

## How to Reproduce

1. R version: 4.6.1. Packages: tidyverse, httr2, jsonlite, rvest, janitor, geosphere, skimr (loaded in the setup chunk of each file).
2. API keys: none needed. All sources are free and open.
3. Knit the four files in `markdowns/` in order, 01 to 04.

## The Final Dataset

- File: `data/processed/team_games_final.csv`
- One row is: one team in one game (each game appears twice, once for each team)
- Rows and columns: 6,336 rows × 40 columns

A second file, `data/processed/team_season_summary.csv`, has one row per team per season (384 rows) with total travel, rest, and the schedule difficulty score.

| Column | Type | Description | Source |
|---|---|---|---|
| game_id | character | ESPN game ID | ESPN |
| season, week | integer | Season year and week number | ESPN |
| team, opponent | character | Team codes (relocated teams recoded) | ESPN |
| home_away | character | Whether the team was home or away | ESPN |
| points_for, points_against | integer | Final score from the team's side | ESPN |
| win_value | numeric | 1 = win, 0.5 = tie, 0 = loss | Calculated |
| venue, game_lat, game_lon | character / numeric | Stadium and its coordinates | ESPN + Wikipedia API |
| roof_type, indoor | character / logical | Open, Fixed, or Retractable roof | Wikipedia scrape |
| temp_max_f, temp_min_f, precip_in, wind_max_mph | numeric | Game-day weather | Open-Meteo |
| cold_game, windy_game, bad_weather | logical | Weather flags | Calculated |
| home_venue | character | Team's home stadium that season | Calculated |
| travel_miles | numeric | Straight-line distance from home stadium (haversine) | Calculated |
| tz_crossed, body_clock_hour, early_body_clock | numeric / logical | Time zones crossed and kickoff time on the team's home clock | Calculated |
| rest_days, opp_rest_days, rest_diff | numeric | Days since last game, for the team and its opponent | Calculated |
| short_week, off_bye | logical | 5 or fewer days of rest / 13 or more days | Calculated |
| international, neutral_site, primetime | logical | Game type flags | ESPN + calculated |

## Data Issues and How We Handled Them

- **Duplicate games:** ESPN listed postponed games twice (for example, the 2017 Buccaneers–Dolphins game moved because of Hurricane Irma). Kept one row per matchup per season, preferring the completed game (3,169 → 3,168).
- **Relocated teams:** recoded STL → LAR, SD → LAC, OAK → LV (and WAS → WSH) so each franchise has one code across all seasons.
- **Time zones:** ESPN kickoffs are in UTC; converted to Eastern time for the game date and primetime flag.
- **Bad coordinate matches:** Wikipedia had no coordinates for Santiago Bernabéu (Madrid) and matched the Munich stadium to the wrong page; both were fixed by hand.
- **Renamed stadiums:** joined on the Wikipedia page title rather than the ESPN name, because old names redirect to the same page.
- **Missing roof types:** demolished stadiums are not on Wikipedia's current list. The Georgia Dome and The Dome at America's Center were set to Fixed; others default to Open. These are marked `roof_source = "assumed"`.
- **Inconsistent roof labels:** values like "Open-air" were standardized so anything containing "Open" is outdoor.
- **Missing values for Tableau:** files are written with blanks instead of "NA" so Tableau reads numeric columns correctly.
- **Blocked source:** Pro-Football-Reference returned HTTP 403, so results come from ESPN scores.

## Validation Table

The observations that break an expected rule (impossible values, duplicates, invalid labels or
codes, failed joins). Produced in `markdowns/04_validate.Rmd`.

| Rule | Rows that break it | What we did |
|---|---|---|
| 12 other rules (duplicates, two rows per game, valid scores, realistic rest, coordinates present, valid team codes, etc.) | 0 | No action needed |
| Home game more than 50 miles from the team's home base | 4 | Real events, kept: 49ers 2020 Weeks 13, 14, 17 played in Arizona (COVID) and Saints 2021 Week 1 in Jacksonville (Hurricane Ida) |
| Completed game missing weather | 6 rows (3 games) | International games in Madrid and Munich; weather source covered U.S. venues only. Kept and excluded from weather analysis |
| Game not completed | 2 rows (1 game) | 2022 Week 17 Bills at Bengals, canceled after Damar Hamlin's cardiac arrest. Excluded from results |

## Limitations

- Weather is daily, not hourly, so it may not match conditions at kickoff.
- Travel assumes a team flies home after every road game; teams sometimes stay on the road between games.
- Only 83 cold-weather road games for dome and warm-weather teams, so that result is strong evidence, not proof.
- Team strength (used for "points vs. expected" in Tableau) is estimated from season scoring margin.
- The 2026 season is incomplete, so 2026 appears in schedule measures but not in win-based results.