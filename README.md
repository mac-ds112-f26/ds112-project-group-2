# The Art of Pitching: An Examination of Various Predictors' Effects on ERA Among MLB Pitchers

## What is this repo about?

This is the final project for DS 112 (Group 2) by Jack Brewer and Ben Beauvais.
It asks what drives a Major League pitcher's earned run average (ERA): whether harder throwers have lower ERAs, which pitching metric is most closely related to ERA, and how closely actual ERA matches expected ERA (xERA).

The data is MLB Statcast data from Baseball Savant for 2016 to 2023: 878 pitcher-seasons from 327 pitchers (the top 100 to 125 pitchers by innings each season, so mostly starters).

Folder map: `index.qmd` is the final report, `data/` holds the raw and cleaned data (`data/clean-data.qmd` builds `data/processed/pitchers_2016_2023.csv`), `eda/` has each member's exploratory analysis, `appx/` and `wa/` hold the proposal, case study and written assignments, `figures/` has the screenshots below, and `docs/` is the rendered website.

## Software needed

- R: 4.6.1
- RStudio: 2026.8.2.200
- Quarto: 1.9.38
- R packages: tidyverse (2.0.0), gt (1.4.0), DataExplorer (0.9.0), renv (to restore package versions)

## How to run it

1. Clone the repo (in GitHub Desktop: File → Clone repository, or `git clone https://github.com/mac-ds112-f26/ds112-project-group-2`).
2. Open `project.Rproj` in RStudio.
3. In the Console, run `renv::restore()` and answer yes to install the package versions in `renv.lock`.
4. Open `index.qmd` and click **Render**.
5. The rendered report is saved to `docs/index.html`. Open it in a web browser.

## Expected output

![Top of the rendered report, showing the title, introduction and research questions](figures/report-top.png)

The top of the report, with the introduction and the three research questions.

![Scatterplot of fastball velocity vs. ERA with a downward trend line](figures/chart-1.png)

Finding 1: harder throwers have slightly lower ERAs, but the relationship is weak.

![Bar chart of each metric's correlation with ERA](figures/chart-2.png)

Finding 2: strikeout rate and whiff rate are the strongest predictors of ERA.

## AI note

We used Claude (Anthropic) to help draft the report text and this README; all numbers were checked against our data. “Build the final report in index.qmd from our EDA” prompt. *Claude*, Claude Opus 5.5 version, Anthropic, 13 Dec. 2026, claude.ai.
