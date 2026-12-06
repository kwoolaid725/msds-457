# MSDS 457 final project: daimondstats

Woohyun Kim's R package for analyzing baseball games scored on paper and read
by the dAImond Inning app. It is for fans and hobbyists who score games;
coaches, players, and scorekeepers at any level; and analysts and students who
use R. The current package is [daimondstats 0.1.0](daimondstats/README.md), with
a [pkgdown site](https://kwoolaid725.github.io/msds-457/). Two vignettes walk
through it: [From scorecard to run value](daimondstats/vignettes/from-scorecard-to-run-value.Rmd)
(batting lines to RE24, and a scored game inside its team's full season) and
[Coaching a season from paper scorecards](daimondstats/vignettes/coaching-a-season.Rmd)
(loading games, season batting rates, pitch-count checks for amateur leagues,
and the season report).

## Version 0.1.0

- `daimond_auth()` and `daimond_games()` download a user's reviewed plays and
  pitcher lines from the dAImond Inning app's read-only API with a personal key.
- `season_report()`: a self-contained one-page HTML report.
- For amateur leagues: `calculate_youth_stats()` adds OBPE (on base including
  reaching on error), ISO, strikeout and walk rates, BABIP, and a small-sample
  flag; `check_pitch_counts()` with `pitch_smart_rules` applies the Pitch Smart
  daily maximums and rest days for ages 7 to 18.
- Tests moved to testthat: 291 expectations covering normal cases, edge cases,
  and expected errors. API tests use mocked responses and never touch the network.
- `inst/extdata/youth_analytics_parity.json` holds R results that the app's
  Python port is tested against.

[Module 5 progress update, two-page PDF](module%205/Kim_Final_Project_Progress_Update_v2.pdf)

## Reviewed real-game collection

The new `reviewed_scorecards` dataset contains **179 plate appearances from five
team scorecards**, with 49 player/game combinations. Each included event was
matched uniquely to an independently downloaded MLB game feed. Counting totals
match the official box score for every included player and team. Ten exported
labels were normalized, with original values and correction notes preserved.

| Team | Date | PA | H | BB | HBP | OBP |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Minnesota Twins | 2024-04-29 | 35 | 4 | 3 | 0 | .200 |
| New York Mets | 2026-04-11 | 41 | 10 | 4 | 0 | .341 |
| Arizona Diamondbacks | 2026-06-15 | 35 | 8 | 3 | 1 | .343 |
| Cleveland Guardians | 2026-06-17 | 33 | 3 | 3 | 0 | .182 |
| St. Louis Cardinals | 2026-07-31 | 35 | 5 | 3 | 0 | .229 |

![Batting outcomes in five reviewed scorecards](module%205/Kim_Module5_batting_stats.png)

This is a small convenience collection across teams and seasons. The chart
summarizes recorded games; it does not rank team strength or supply a complete
reference season. OBP uses pooled counts within each game. The original Twins
example remains available and overlaps the new collection.

## Run value (RE24) on real games

Version 0.0.4 adds `reviewed_base_out`: outs, occupied bases and runs for all
188 offensive events of the five reviewed team sides, rebuilt from MLB
play-by-play feeds. The 179 batting events join one to one with
`reviewed_scorecards`; nine steals, wild pitches, passed balls and pickoffs are
credited to the runner. Every row matches the feed's post-play state, and each
half-inning's runs match the official linescore. RE24 uses the published
FanGraphs matrix (`run_expectancy_fangraphs`, 4.15 runs per game).

| Team | Runs | RE24 |
| --- | ---: | ---: |
| New York Mets | 6 | 1.851 |
| Arizona Diamondbacks | 4 | 0.312 |
| Cleveland Guardians | 4 | -0.149 |
| Minnesota Twins | 3 | -1.149 |
| St. Louis Cardinals | 1 | -3.149 |

![RE24 by player, five reviewed scorecards](analysis/re24_by_player.png)

A team's RE24 for a game equals its runs minus 0.461 for each inning batted,
which the tests check. One matrix is applied to all games, and totals over a
few plate appearances are noisy.

## Real season comparison

Version 0.0.5 adds `season_games()`, which turns an MLB Stats API schedule into
one row per completed game, and `reviewed_team_seasons`, the full 162-game
regular season for each scorecard team. Win totals match each schedule's final
league record. `compare_personal_season()` now runs on real games: the scored
Twins game, a 3-2 road win, falls at about the 58th percentile of 2024 Twins
road-game run differentials.

## Structure and reproduction

```text
daimondstats/
  DESCRIPTION, NAMESPACE, LICENSE, README.md
  R/             # Eleven public functions and dataset documents
  man/           # Installed help
  data/          # Reviewed collection, base-out events, RE matrix, team seasons, Pitch Smart rules, examples
  data-raw/      # Source CSVs, audit, feed manifest, MLB schedules, build scripts
  inst/extdata/  # Official counting fixtures, API sample, R/Python parity fixture
  inst/guides/   # Scorecard data guide
  tests/testthat # Nine testthat files: normal, edge, and error cases
  vignettes/     # Coaching a season; From scorecard to run value
module 5/        # Updated chart, R script, numerical summary, progress PDF
analysis/        # RE24 plot and script; earlier Week 4 inning plot
validation/      # Package-check log and verification explanation
```

From the repository root:

```sh
R CMD build daimondstats
R CMD INSTALL daimondstats_0.1.0.tar.gz
R CMD check --as-cran --no-manual daimondstats_0.1.0.tar.gz
Rscript analysis/re24_by_player.R
Rscript "module 5/Kim_Module5_batting_stats.R"
```

The chart script requires ggplot2; the package uses base R and requires R >= 4.1.0.
[Chart source](module%205/Kim_Module5_batting_stats.R) and
[numerical summary](module%205/Kim_Module5_game_summary.csv) are included.
Rebuild the reviewed R dataset from its included CSV by running
`Rscript data-raw/reviewed-scorecards.R` from the package root. The full source
verification additionally requires the saved app results and downloaded feeds.
`python3 data-raw/base-out-states.py FEED_DIR` rebuilds the base-out CSV from
downloaded feeds; [their hashes](daimondstats/data-raw/base-out-manifest.json)
are recorded.

## Verification and package checks

The audit inspected 155 saved result files, including multi-card children:
184 component cards, of which eleven had stored event references. Five passed
complete event coverage, card review, and live MLB counting-total checks.
Incomplete cards, extra detections, duplicate processing and unresolved scoring
conflicts were excluded. Source exports may already contain contextual
corrections; agreement is not an independent classifier-accuracy estimate.

- [Audit decisions](daimondstats/data-raw/scorecard-audit.csv)
- [Source and feed manifest with SHA-256 hashes](daimondstats/data-raw/verification-manifest.json)
- [Verification explanation](validation/README.md)
- [Official game totals](daimondstats/inst/extdata/reviewed_game_totals.csv)
- [Official player totals](daimondstats/inst/extdata/reviewed_player_totals.csv)

The December 5, 2026 `R CMD check --as-cran --no-manual` of version 0.1.0 on
R 4.5.1 ran all examples, the testthat suite, and both vignettes, with 0 errors,
0 warnings, and 1 NOTE: CRAN's standard "New submission" message.
[Check log](validation/R-CMD-check.log). PDF manual generation was not checked.

## Final deliverables

The technical documentation, how-to guide, and presentation are prepared
separately for Canvas submission.

AI assistance: An OpenAI assistant helped with implementation, verification,
tests, documentation, the chart, and the progress update. Claude helped with the
version 0.0.4 to 0.1.0 base-out data, RE24 plot, vignettes, season adapter,
amateur batting statistics, pitch-count check, API client, season report, and tests.
