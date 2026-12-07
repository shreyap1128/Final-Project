# Final-Project

#group 8 - Baseball Matthew Hoppenrath, Josh Burlingme, Jacob Natzke, Oliseloka Aroh, Shreya Patil

This CMSE 202 group project asks whether an MLB team's payroll can predict its season record, and how accurately. Using payroll and win–loss data for all 30 teams from 2011–2024 (mlb_payrolls.csv), we ranked each team's payroll within its season and compared those ranks to wins, using win percentage to account for the 60-game 2020 season. The notebook (Group_8graphs.ipynb) visualizes the relationship with a 2024 wins-by-payroll bar chart and a 2011–2024 heatmap, fits a linear regression, measures predictive accuracy with a scikit-learn backtest (predicting each season using only earlier seasons), and runs a 10,000-season Monte Carlo simulation of 2024.

We found that payroll matters, but only a little: each spot lower in payroll rank costs about half a win, and payroll rank explains only about 13% of the variation in team wins. In the backtest, the payroll model missed by about 9.7 wins per team on average, compared to 10.5 for simply guessing every team is average. In the simulation, the top-payroll team had a 45% chance of winning 90+ games versus 8% for the lowest. Payroll improves a team's odds, but it can't predict a season accurately on its own. The full analysis is in our Final Report (Google Doc).
