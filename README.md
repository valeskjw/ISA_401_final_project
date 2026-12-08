# What Makes a March Madness Underdog Win? Predictors of NCAA Tournament Upsets

ISA 401 Final Project, Fall 2026, Team 5, Section B

## Submission

| Item | Link |
|---|---|
| Dashboard (Tableau Public or Power BI) | [https://public.tableau.com/app/profile/dominic.sanchez3536/viz/MarchMadnessUpsetsStoryboard/WhatmakesanNCAAtournamentunderdogwin] |
| Recorded technical presentation (YouTube, unlisted) | [https://youtu.be/NSbE_yQh5X0] |
| This repository | [https://github.com/valeskjw/ISA_401_final_project] |

## Team

| Member | What I built | Portfolio project entry |
|---|---|---|
| Joseph Valeski | Visualizations (Expert Topics, Expert Topics with Significance, PPG, barthag, Strength of schedule, injuries, stat coverage, upsets by conference, Top2Avg, StarBPM), Markdowns (StatSignificance, 01Basketballstats, travel data, other school stats, Player Stats, season stats, expert advice, Final_Project) | [https://github.com/valeskjw/portfolio/tree/main/projects/ISA_401_final_project] |
| [Dominic Sanchez] | [Visualizations (Upset Rates by Seed, Recent Winning Percentage, Upset Rate by Three Point Percentage, Upset Rates by Steals per Game)] | [https://dsanchez8306.github.io/portfolio/] |
| [Nick Begany] | [Markdowns (Upsets by year, Travel distance correlation, Upsets by school size, Bench depth) Visualizations (Upset rate by school size, Upset rate by bench depth)] | [https://github.com/nbegany/portfolio] |

Each member adds this project to their own portfolio site, in their own words, with a link back to this repository and the dashboard, and updates the Skills section of their portfolio and of their business_intelligence README with skills they used in this project.

## The Question

Which team statistics separate the NCAA men's tournament underdogs that win from the underdogs that lose? An upset is a game won by the team with the worse seed, where the seeds differ by 5 or more (for example a 12 beating a 5, or a 6 beating a 1). The First Four is excluded. That leaves 1,548 underdog games from 1985 to 2025, and 329 of them (about 21%) were upsets.

Most bracket advice rests on a few headline numbers and expert opinion. This project builds one game-level dataset that puts the underdog and the favorite side by side on 72 statistics, from box scores and efficiency ratings to travel distance, injuries, coaching experience and school characteristics. It then tests every statistic for whether it separates winning underdogs from losing ones, correcting for the many comparisons, and checks the results against the concepts that tournament analysts write about. Nobody publishes this combined dataset: the sources start in different years, use different team names and keys, and had to be collected through scraping, APIs and LLM extraction and matched together.

## Data Sources

At least three real-world sources, collected with at least two methods (web scraping, API, LLM extraction from text).

| Source | Link | Method | One row is | Code |
|---|---|---|---|---|
| Kaggle March Machine Learning Mania 2026 (tournament results, seeds, regular-season box scores, coaches) | https://www.kaggle.com/competitions/march-machine-learning-mania-2026/data | CSV download (GitHub-hosted copy) | one game, or one team in one game | `01 Basketball Stats.Rmd`, `season stats.Rmd`, `other school stats.Rmd` |
| Bart Torvik team ratings (barthag, adjusted offense, defense and tempo, strength of schedule) | https://github.com/andreweatherman/toRvik | R package (`toRvik`) | one team in one season | `01 Basketball Stats.Rmd` |
| Player statistics and player game logs | https://github.com/andreweatherman/cbbdata | R package and API (`cbbdata`, free account) | one player in one season, or one player in one game | `Player Stats.Rmd` |
| College Scorecard (acceptance rate, school characteristics) | https://api.data.gov/ed/collegescorecard/v1/schools | REST API (`httr2`) | one school | `other school stats.Rmd` |
| Wikipedia (tournament pages by year, list of Division I schools) | https://en.wikipedia.org/wiki/NCAA_Division_I_men%27s_basketball_tournament | Web scraping (`rvest`) | one tournament site, or one school | `travel data.Rmd`, `other school stats.Rmd` |
| Geoapify geocoding and OSRM routing | https://www.geoapify.com / https://project-osrm.org | REST API (`httr2`) | one address, or one route | `travel data.Rmd` |
| Tournament and bracket articles (CBS Sports, Sports Illustrated, Bleacher Report, The Ringer, Fox Sports) | listed in `data/expert_articles.csv` | Web scraping (`rvest`) | one article | `Expert Advice.Rmd` |
| OpenAI model through `ellmer` (structured output) | https://ellmer.tidyverse.org | LLM extraction from text | one passage or one school name | `travel data.Rmd`, `other school stats.Rmd` |

The LLM extraction does two jobs. It reads the host city and arena of each tournament game out of the Wikipedia text, and it expands abbreviated school names so they can be matched to College Scorecard. Every match carries a confidence label and a note so weak ones can be reviewed by hand.

### What we acquired ourselves and what we reused

The Kaggle files (tournament results, seeds, season box scores, coach history) are a published competition dataset and give the game list and 34 of the 72 statistics (season results, box score and four factors, form and schedule, coach tenure). The other 38 statistics come from sources we collected and matched ourselves: 15 Torvik ratings (`toRvik` API wrapper), 16 player statistics and 2 missing-player measures (`cbbdata` API), travel distance (Wikipedia scraping, LLM extraction of host cities, Geoapify geocoding and OSRM routing) and 4 school facts (College Scorecard API, with LLM-assisted name matching). The 99 expert articles were also scraped by us. Kaggle only supplies the list of games and identifiers that everything else is joined onto.

Expert article list: the 99 article URLs in `data/expert_articles.csv` were collected by hand from web searches for each tournament's bracket and upset advice (CBS Sports, Sports Illustrated, Bleacher Report, The Ringer, Fox Sports) and are the only manually compiled input. `Expert Advice.Rmd` reads that list, scrapes each page and counts the keywords.

## Pipeline

| Step | File | What it does |
|---|---|---|
| 1. Acquire | `01 Basketball Stats.Rmd`, `season stats.Rmd`, `other school stats.Rmd`, `Player Stats.Rmd`, `travel data.Rmd`, `Expert Advice.Rmd` | Pulls each source and saves the raw result to `data/`. Downloads are cached (`data/kaggle/`, `data/torvik_cache/`, `data/geocode_cache.csv`) so a rerun does not hit a site or bill an API twice. |
| 2. Clean and transform | same files as step 1 | Converts seeds like `W01` or `X12a` into numbers, defines the upset, builds team-season and team-game statistics, standardizes names across sources with a crosswalk, geocodes venues and schools, and computes travel miles. |
| 3. Merge | `Stat Significance.Rmd` | Joins everything on `Season + TeamID`, `GameID + TeamID` and `TeamID`, then reshapes to one row per underdog game with underdog (`U_`), favorite (`F_`) and disparity (`D_` = underdog minus favorite) versions of each stat. Writes `data/final_dataset.csv`. |
| 4. Validate and summarize | `Stat Significance.Rmd` | Checks the join keys and the final dataset against the rules below, writes `data/validation_summary.csv` and `data/validation_violations.csv`, writes `data/stat_coverage.csv` (percent coverage and nulls for every column), and tests all 216 stat versions with a Benjamini-Hochberg correction. |

Raw downloads and cached pulls stay in `data/kaggle/`, `data/torvik_cache/` and the per-source CSVs in `data/`. The cleaned and merged files are `data/final_dataset.csv` and `data/stat_coverage.csv`.

## How to Reproduce

R version: [FILL IN: run `R.version.string` in the console and paste the result, for example 4.4.1]. Packages: `tidyverse`, `lubridate`, `janitor`, `toRvik`, `cbbdata`, `rvest`, `httr2`, `ellmer`. Each file has a setup chunk that installs what it needs.

API keys are read from a local `.Renviron` file with `Sys.getenv()`. The file is listed in `.gitignore` and is not in this repository. Create it in the project folder with these variable names (values are your own keys):

| Variable | Used by | Where to get it |
|---|---|---|
| `CBD_USER`, `CBD_PW` | `Player Stats.Rmd` | free `cbbdata` account |
| `COLLEGE_SCORECARD_API_KEY` | `other school stats.Rmd` | https://api.data.gov/signup/ (free) |
| `OPENAI_API_KEY` | `other school stats.Rmd`, `travel data.Rmd` (via `ellmer`) | OpenAI account |
| `GEOAPIFY_API_KEY` | `travel data.Rmd` | free Geoapify key; without it the file falls back to OpenStreetMap Nominatim |
| `GOOGLE_MAPS_API_KEY` | `travel data.Rmd` (optional) | only used if set and Geoapify is not |

Restart R after editing `.Renviron`. The refresh switches near the top of each file are `FALSE` by default, so the saved CSVs in `data/` are reused and no key is needed to rerun the merge.

Knit the files in this order:

1. `01 Basketball Stats.Rmd` (tournament games, the upset list, season and box-score stats and Torvik ratings that later files read)
2. `season stats.Rmd`, `other school stats.Rmd` (form and schedule, coach tenure, school facts), `Player Stats.Rmd`, `travel data.Rmd` (any order after step 1)
3. `Expert Advice.Rmd` (reads `data/expert_articles.csv`)
4. `Stat Significance.Rmd` (merge, validation and significance tests)

`UpsetsbySchoolSize.Rmd`, `Upsets_by_Year.Rmd`, `BenchDepth.Rmd` and `TravelDistanceCorrelation.Rmd` build the chart files used in Tableau and are not needed for the final dataset.

## The Final Dataset

File: `data/final_dataset.csv`

One row is: one tournament underdog game (a game where the seeds differ by 5 or more, First Four excluded), 1985 to 2025.

Rows and columns: 1,548 rows and 233 columns (17 identifier columns plus 72 statistics, each in an underdog, favorite and disparity version).

| Column | Type | Description | Source |
|---|---|---|---|
| `GameID` | text | Unique game key, `Season_DayNum_WTeamID_LTeamID` | Kaggle |
| `Season` | integer | Tournament season, 1985 to 2025 (no 2020) | Kaggle |
| `Round`, `DayNum` | integer | Tournament round and day number | Kaggle |
| `UnderdogName`, `FavoriteName` | text | Team names | Kaggle |
| `USeed`, `FSeed` | integer | Seeds of the underdog and the favorite | Kaggle |
| `SeedGap` | integer | `USeed - FSeed`, always 5 or more | derived |
| `UnderdogWon` | 0/1 | 1 if the underdog won (an upset) | derived |
| `Outcome` | text | "Upset win" or "Upset loss" | derived |
| `UID`, `FID` | integer | Team IDs of the underdog and the favorite | Kaggle |
| `UnderdogConf`, `FavoriteConf` | text | Conference code of each team that season (from 2001) | Kaggle conference tournament games |
| `UnderdogConfName`, `FavoriteConfName` | text | Readable conference name | derived |
| `U_*`, `F_*`, `D_*` Season results | numeric | Wins, losses, win %, points for and against, average margin | Kaggle regular season |
| Box score and four factors | numeric | Shooting, rebounding, turnovers, free throws and the four factors (from 2003) | Kaggle detailed results |
| Player stats | numeric | Star power, depth and roster production measures (from 2008) | `cbbdata` |
| Missing players | numeric | Minutes played by players who missed the game (from 2008) | `cbbdata` |
| Torvik ratings | numeric | `barthag`, `adj_o`, `adj_d`, `adj_t`, strength of schedule (2008 to 2023) | `toRvik` |
| Travel | numeric | Straight-line and driving miles from campus to the game site (from 2010) | Wikipedia, Geoapify, OSRM |
| Coach tenure | numeric | Years the head coach has been at the school | Kaggle |
| School facts | numeric | Acceptance rate and other school characteristics | College Scorecard |

Each statistic appears as `U_<stat>` for the underdog, `F_<stat>` for the favorite and `D_<stat>` for the disparity (underdog minus favorite). The full list with coverage for every column is in `data/stat_coverage.csv`.

Coverage differs a lot by statistic because each source starts in a different year:

| Stat group | Available from | Share of the 1,548 games |
|---|---|---|
| Season results, coach tenure | 1985 | 100% |
| School facts | 1985 | 99% |
| Box score and four factors | 2003 | 55% |
| Player stats | 2008 | 43% |
| Missing players | 2008 | 40% |
| Torvik ratings | 2008 (none for 2024 and 2025) | 38% |
| Travel miles | 2010 | 38% |

## Data Issues and How We Handled Them

- **Different team names in every source.** Torvik uses its own names for 370 teams. 284 matched automatically to the Kaggle names, 86 were matched by hand into `data/torvik_team_crosswalk.csv`, and `data/torvik_unmatched_teams.csv` lists anything still unresolved.
- **School matching.** Kaggle school names do not match College Scorecard names. An LLM proposed 67 expansions with a confidence label, low-confidence matches were flagged for review, and unresolved names are listed in `data/school_stats_unmatched.csv`. 39 teams were flagged in total.
- **Sources that start in different years.** Missing values follow the date range and are not random: Torvik ratings run only 2008 to 2023, box scores start in 2003, player data in 2008 and travel in 2010. Nothing is imputed. Every test uses only the games that have that statistic, and coverage is reported next to each result.
- **Torvik pulls for 2024 and 2025 failed** because the files are not in the `toRvik` data repository. They are logged as failed and skipped so they are picked up if the repository is updated.
- **Games without a location.** Tournament sites were extracted from Wikipedia text by an LLM. 170 venue rows were collected for 2010 to 2025, 256 addresses were geocoded, and 23% of the 2,002 team-games could only be geocoded to the city level, which is recorded in a precision column.
- **Expert articles.** 99 article URLs were collected by hand (`data/expert_articles.csv`) and 87 had readable text. The rest are excluded from the keyword counts. Articles with no readable date are kept but flagged so they can be checked by hand.
- **Join keys.** `GameID`, `Season + TeamID` and `TeamID` are checked for uniqueness with `stopifnot()` before every join, so a join cannot silently repeat games.

## Validation Table

The observations that break an expected rule (impossible values, duplicates, invalid labels or codes, failed joins). Produced in the validation chunk of `Stat Significance.Rmd`, which writes the counts to `data/validation_summary.csv` and every breaking row to `data/validation_violations.csv`.

| Rule | Rows that break it | What we did |
|---|---|---|
| `GameID` is unique | 0 | Checked in the validation chunk and asserted with `stopifnot()` before each join |
| Seed gap is 5 or more and equals `USeed - FSeed` | 0 | Checked in the validation chunk |
| Seeds are between 1 and 16 | 0 | Checked in the validation chunk |
| `UnderdogWon` is 0 or 1 and agrees with `Outcome` | 0 | Checked in the validation chunk |
| Underdog and favorite are different teams (`UID` is not `FID`) | 0 | Checked in the validation chunk |
| Season is 1985 to 2025 and has no 2020 games | 0 | Checked in the validation chunk |
| Percentages (win %, shooting %, minute shares, acceptance rate) are between 0 and 1 | 0 | Checked in the validation chunk |
| Miles and missing minutes are not negative | 0 | Checked in the validation chunk |
| Torvik and school names without a match | 86 Torvik names needed a manual match, 39 schools flagged | Hand-built crosswalk and review file (see Data Issues) |
| Statistics with no values for a game | Varies by column, see `data/stat_coverage.csv` | Left as null and excluded from that stat's test |

## Limitations

- **Association, not cause.** The tests show which statistics differ between winning and losing underdogs. They do not show that a statistic causes an upset, and a few hundred upsets over 40 years is a small sample for 216 tests. Of the 216 tests, 35 stay significant after the Benjamini-Hochberg correction, so some real effects may be missed and a few of the rest may be chance.
- **Uneven coverage.** Each statistic is tested on a different set of games, so results for a 1985 to 2025 stat and a 2010 to 2025 stat are not like-for-like. Comparing them directly would need the tests rerun on only the seasons that have all the data.
- **Definition of an upset.** A seed gap of 5 or more is our choice. Other cutoffs, or measuring by a ratings gap instead of seed, would change which games count.
- **Ratings and player data have gaps.** Torvik ratings are missing for 2024 and 2025, and the missing-players statistic is missing for 2024. The most recent tournaments are therefore under-represented in those statistics.
- **Season-level statistics.** Most team statistics describe the whole regular season and do not capture a team's form or injuries going into one particular game, except where a game-level version is built (missing minutes, form and schedule, travel).
- **Approximate travel.** Travel uses straight-line and driving distance from campus. Teams often fly, and 23% of team-games are geocoded to the city level only.
- **LLM and keyword methods.** LLM school and venue matches are checked and flagged but not guaranteed. Expert concept counts show how often an idea is mentioned in 87 articles from five outlets, not whether it is true.
- **What the dataset cannot answer.** It does not predict a specific bracket, does not include betting lines or injuries reported on game day, and has no data for the cancelled 2020 tournament.
