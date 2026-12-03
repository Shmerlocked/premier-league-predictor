# Premier League title predictor

Predicts each team's chance of winning the Premier League.

**How it works**
1. Rates every team with Elo ratings, built from match results since 2010/11.
2. Predicts each remaining match as a home win, draw or away win.
3. Simulates the rest of the season 10,000 times and counts how often each team finishes first.

The model is tested on past seasons and compared with bookmaker odds.

**Tools:** Python, pandas, scikit-learn, Jupyter (VS Code)
**Data:** football-data.co.uk, included in /data for reproducibility

*Work in progress.*
