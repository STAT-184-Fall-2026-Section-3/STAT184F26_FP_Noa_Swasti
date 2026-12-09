# Dancing with the Stars: Judges’ Scores and Competition Outcomes

## Project Overview

This project explores how judges’ scores relate to team outcomes on Season 35 of *Dancing with the Stars*. We focus on the celebrity–professional dancer pairs who competed during the season.

Our report includes summary tables and graphs made in R.

## Research Questions

1. How does the average score of the finalists compare to their final placement? 
2. Is there a relationship between a team's average judges' scores and the week in which they are eliminated from Dancing with the Stars?

## Data Sources

- [Poptistics Instagram post](https://www.instagram.com/poptistics/p/Dd9cK-AkRZx/): provided weekly judges’ score information.
- [Wikipedia: Dancing with the Stars season 35](https://en.wikipedia.org/wiki/Dancing_with_the_Stars_(American_TV_series)_season_35): provided team results, last week competed, and final placements.

Each case represents one celebrity–professional dancer pair. The data include 16 teams. Weekly judges’ scores are represented as percentages so scores can be compared across weeks with different possible totals. The team average is calculated from the weeks they competed.

## Repository Files

- `final_project.qmd` — the reproducible report source.
- `datasets/` — the CSV files used in the analysis.
- `final_project.pdf` — the rendered report, when included.

## Reproducing the Report

1. Clone or download this repository.
2. Open the `.Rproj` file in RStudio.
3. Open `final_project.qmd`.
4. Select **Render** to create the PDF.

Keep the CSV files in the `datasets` folder so the report can read them.

The analysis uses R, Quarto, and the `tidyverse` and `knitr` packages.

## Limitations

This project analyzes one season. We do not have audience vote data, so we cannot measure how audience votes affected team outcomes.

## Team

Noa and Swasti
