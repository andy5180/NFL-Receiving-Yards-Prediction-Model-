# NFL-Receiving-Yards-Prediction-Model-

Overview

Receiving yards are the most common way to judge a wide receiver, but they depend on many things: how often a player is targeted, how deep those targets are, how many tackles they break, and more. This project asks how well those underlying stats can explain and predict a season's receiving yards.

Data
Source: Pro Football Reference receiving statistics
Seasons: 2020-2025
Train/test split: trained on 2020-2024, tested on the 2025 season
Method
Initial model: receiving yards regressed on ten numerical predictors, none of which are yardage stats:
games played
targets
receptions
passer rating when targeted
broken tackles
receptions per broken tackle
drops
average depth of target
touchdowns
first downs
Model selection: backward elimination with step() to reach a final, simpler model.
Diagnostics: residual plot, Q-Q plot, and actual-vs-predicted plot to check model assumptions and fit.
Evaluation: RMSE on the held-out 2025 season, compared against a null (intercept-only) baseline.
Results
Model	RMSE (yards)
Null model	~200
Final model	~41.4

The final model cuts prediction error from roughly 200 yards to about 41 yards compared with simply predicting the average.

Repository Contents
├── data/          # PFR receiving data (2020-2025)
├── analysis.R     # data cleaning, modeling, and evaluation   <-- update filename
├── slides/        # presentation slides                        <-- update if included
└── README.md
How to Run
Clone the repository.
Open the project in RStudio.
Run the analysis script to reproduce the model and plots.

Requirements: R and the packages loaded at the top of the analysis script <-- list them, e.g. tidyverse

Notes

This project was originally presented as a 7-minute talk to an audience with no football background, so the slides focus on intuition and model performance over football jargon.
