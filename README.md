# Determining the Efficiency of a Professional Basketball Player

**Ayomide Banjo-Obaleye & Adejare Adesokan**, CMPS 3160: Introduction to Data Science

🌐 **[View the full tutorial](https://adejareadesokan.github.io/nba-statistics-project/)**

## Overview

Points per game is the stat most fans use to judge a scorer, but it doesn't show how many shots a player needed to get those points. This project uses **true shooting percentage (TS%)** to ask whether the NBA's highest scorers are also its most efficient. The data covers 350 rotation players from the 2025-26 regular season.

## Key findings

- **Weak overall link.** Across the league, scoring volume is only weakly related to efficiency (r = 0.22). Points explain under 5% of the variation in TS%.
- **Strong link within positions.** Inside each position the relationship is much stronger for guards (r = 0.59 for point guards). It holds in a regression that controls for position and shot profile: about +1.2 TS% points per 10 extra points per game.
- **Centers are the most efficient position** (Welch's ANOVA, p ≈ 10⁻⁸). They beat every other position by 4 to 6.5 TS% points.
- **Free throws matter more than threes.** Free-throw rate is the strongest shot-profile driver of efficiency. Three-point rate has no significant effect once position is controlled for.

## Data

Both tables come from [Basketball Reference](https://www.basketball-reference.com/) for the 2025-26 NBA regular season:

| File | Source |
|---|---|
| `data/raw/per_game.csv` | [Per-game stats](https://www.basketball-reference.com/leagues/NBA_2026_per_game.html) |
| `data/raw/advanced.csv` | [Advanced stats](https://www.basketball-reference.com/leagues/NBA_2026_advanced.html) |

**Cleaning steps:**
- Removed the per-team rows for traded players, keeping each player's combined season row.
- Split the awards column into separate variables.
- Set the data types.
- Filtered to players with 20+ games and 15+ minutes per game.
- Merged the two tables on the unique player ID.

## Methods

| Model | Question | Method |
|---|---|---|
| 1 | Do higher scorers shoot more efficiently? | One-sided Pearson and Spearman correlation tests, overall and within each position (Holm-corrected) |
| 2 | Does efficiency differ by position? | Levene's test, then Welch's ANOVA and Kruskal-Wallis, then pairwise Welch t-tests and Tukey HSD |
| 3 | Does volume matter once position and shot profile are fixed? | Multiple linear regression with HC3 robust standard errors, VIF and residual checks, 5-fold cross-validation |

## Running the notebook

The notebook loads the data directly from this repository, so no downloads are needed.

```bash
pip install pandas numpy matplotlib scipy statsmodels scikit-learn
jupyter notebook NBA_statistics_project.ipynb
```

It also runs as-is in [Google Colab](https://colab.research.google.com/), where every library is preinstalled.

## Built with

Python · pandas · NumPy · Matplotlib · SciPy · statsmodels · scikit-learn
