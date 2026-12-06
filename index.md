# daimondstats

daimondstats turns baseball and softball games scored on paper into
stats you can use. The dAImond Inning app reads photographed scorecards;
this package analyzes the reviewed plays: standard batting lines, run
value (RE24), comparisons of the games you scored with a team’s full
season, and a one-page season report. For amateur leagues it also
calculates on-base percentage with errors (OBPE) and checks pitch counts
against Pitch Smart.

## Intended audience

The package is for fans and hobbyists who score MLB or other games on
paper; coaches, players, and team scorekeepers at any level; and sports
analytics students and analysts who use R. It answers questions such as
how each batter did, which plate appearances changed a game the most,
and whether the games someone scored were typical of a team’s season. It
does not establish that attending or scoring a game changes its outcome.

## Installation

Requires R 4.1.0 or later. Install from GitHub:

``` r
# install.packages("remotes")
remotes::install_github("kwoolaid725/msds-457", subdir = "daimondstats")
```

To include the vignettes, add `build_vignettes = TRUE` (needs `knitr`
and `rmarkdown`). They are also on this site under Articles.

The runtime uses `jsonlite` (MLB schedules, reports) and `httr2` (the
app’s API) plus packages distributed with R (`graphics`, `grDevices`,
`stats`, `utils`); plots use base R graphics. `roxygen2` is an optional
development dependency for generating help files.

## Basic usage

``` r
library(daimondstats)
# Batting lines from five reviewed MLB scorecards (totals match the box scores):
batting <- calculate_batting_stats(reviewed_scorecards)
head(batting[order(-batting$OPS),
             c("player", "team", "PA", "H", "BB", "OBP", "SLG", "OPS")])
# Real RE24 for the same games; any subset of plays can be plotted:
impact <- calculate_run_impact(reviewed_base_out, run_expectancy_fangraphs)
plot_run_impact(impact, top = 12)
# plot_run_impact(subset(impact, team == "New York Mets"), top = Inf)
# Was the scored Twins game unusual within the 2024 Twins season?
twins <- subset(reviewed_team_seasons, team == "Minnesota Twins")
set.seed(457)
compare_personal_season(twins, "746804", metric = "run_diff")$summary
# Fictional eight-game reference season for learning the interface:
games <- data.frame(game_id = letters[1:8], team = "Demo", season = 2026,
  home = rep(c(TRUE, FALSE), 4), win = c(1, 0, 1, 1, 0, 0, 1, 0))
set.seed(457)
result <- compare_personal_season(games, c("a", "b", "c"), simulations = 100)
result$summary
# One-page HTML season report:
season_report(reviewed_scorecards, "season.html", min_pa = 4)
# Your own games from the app (needs an API key from Settings > API keys):
# daimond_auth("di_pat_...")
# season <- daimond_games(from = "2026-04-01")
# For amateur leagues: on-base percentage with errors (OBPE)...
obpe <- calculate_youth_stats(reviewed_scorecards, min_pa = 4)
head(obpe[order(-obpe$OBPE), c("player", "PA", "OBP", "OBPE")])
# ...and a Pitch Smart check on a fictional 12U month
# (add pitch_check = checks to season_report() to include the flags):
checks <- check_pitch_counts(demo_pitch_log)
checks[checks$status != "ok", ]
```

![Horizontal bar chart of total RE24 for the 12 players with the largest
totals across five reviewed
scorecards](reference/figures/README-run-impact.png)

Horizontal bar chart of total RE24 for the 12 players with the largest
totals across five reviewed scorecards

The comparison returns observed averages, a simulated reference range,
and a percentile. The range describes sampled game collections, not a
causal effect.

## Available functions

- [`daimond_auth()`](https://kwoolaid725.github.io/msds-457/reference/daimond_auth.md)
  and
  [`daimond_games()`](https://kwoolaid725.github.io/msds-457/reference/daimond_games.md)
  download your reviewed scorecards from the dAImond Inning app with a
  personal API key.
- [`import_scorecards()`](https://kwoolaid725.github.io/msds-457/reference/import_scorecards.md)
  reads a Plays CSV and retains review flags.
- [`calculate_batting_stats()`](https://kwoolaid725.github.io/msds-457/reference/calculate_batting_stats.md)
  returns player/game counts and BA, OBP, SLG, OPS.
- [`calculate_run_impact()`](https://kwoolaid725.github.io/msds-457/reference/calculate_run_impact.md)
  adds RE24 using a supplied 24-state expectancy table.
- [`plot_run_impact()`](https://kwoolaid725.github.io/msds-457/reference/plot_run_impact.md)
  draws total RE24 by player for any set of plays and returns the
  totals.
- [`season_games()`](https://kwoolaid725.github.io/msds-457/reference/season_games.md)
  turns an MLB schedule into one row per completed game.
- [`compare_personal_season()`](https://kwoolaid725.github.io/msds-457/reference/compare_personal_season.md)
  samples comparable game collections.
- [`season_report()`](https://kwoolaid725.github.io/msds-457/reference/season_report.md)
  writes a self-contained one-page HTML season report.

For amateur leagues:

- [`calculate_youth_stats()`](https://kwoolaid725.github.io/msds-457/reference/calculate_youth_stats.md)
  returns OBPE, ISO, strikeout and walk rates, and BABIP, pooled across
  games, with a small-sample flag.
- [`check_pitch_counts()`](https://kwoolaid725.github.io/msds-457/reference/check_pitch_counts.md)
  checks pitching days against Pitch Smart daily maximums and rest days
  (ages 7 to 18).

## Data and current limits

`reviewed_scorecards` contains 179 plate appearances from five team
scorecards, spanning multiple teams and seasons. It is not a complete
reference season. `reviewed_base_out` adds MLB base-out transitions for
the same team sides (188 events, joined one to one with the 179 plate
appearances), and `run_expectancy_fangraphs` is the published FanGraphs
matrix. `reviewed_team_seasons` holds the full 162-game season for each
scorecard team, built from MLB schedules, for real season comparisons.
`twins_scorecard_2024` holds 35 Twins plays from April 29, 2024, and
`demo_scorecards` holds 11 fictional entries for checking formulas by
hand. For the amateur-league functions, `pitch_smart_rules` holds the
Pitch Smart limits used by
[`check_pitch_counts()`](https://kwoolaid725.github.io/msds-457/reference/check_pitch_counts.md),
and `demo_pitch_log` is a fictional 12U pitching month. Run-impact
inputs must be independently verified by the caller. Review flagged
plays before calculating batting statistics and avoid duplicate game
imports.

Two vignettes walk through real use:
[`vignette("from-scorecard-to-run-value")`](https://kwoolaid725.github.io/msds-457/articles/from-scorecard-to-run-value.md)
goes from batting lines to RE24 and places a scored game inside its full
season, and
[`vignette("coaching-a-season")`](https://kwoolaid725.github.io/msds-457/articles/coaching-a-season.md)
covers loading data, OBPE, pitch counts, and the season report. See
[`?compare_personal_season`](https://kwoolaid725.github.io/msds-457/reference/compare_personal_season.md)
and
[`?calculate_run_impact`](https://kwoolaid725.github.io/msds-457/reference/calculate_run_impact.md)
for input contracts, runnable examples, return values, and
interpretation limits. The [scorecard data
guide](https://github.com/kwoolaid725/msds-457/blob/main/daimondstats/inst/guides/scorecard-data-guide.md)
retains detailed provenance, validation rules, and development checks.

## Development status and license

Version 0.1.0 connects the package to the dAImond Inning app and adds
season reports, plus OBPE and Pitch Smart checks for amateur leagues;
tests now use testthat. Version 0.0.5 added
[`season_games()`](https://kwoolaid725.github.io/msds-457/reference/season_games.md)
and real team seasons. Version 0.0.4 added real-event RE24 data, a
plotting function, and a vignette. From the repository root, regenerate
documentation with `roxygen2::roxygenise("daimondstats")`. The package
uses the MIT license; see `LICENSE`. ChatGPT assisted with
implementation and documentation, including the documentation review on
November 1, 2026. Claude assisted with the version 0.0.4 to 0.1.0
base-out data, plot function, vignettes, season adapter, amateur batting
statistics, pitch-count check, API client, and season report.
