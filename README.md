# # Bundesliga Analysis with PySpark

Analysis of German Bundesliga match data using PySpark on Databricks.

## What it does

Builds a league table for each Bundesliga season from 2000 to 2010, and returns the champion of each season.

## How it works

- The dataset is loaded into Databricks cloud storage.
- A working directory is created and its path is shown.
- Matches are filtered to the German first division (Div = D1).
- Home and away records are aggregated separately per team and season: wins, losses, draws and goals.
- The two are joined into one league table with goals scored, goals against, goal difference and win percentage.
- Each season is ranked by win percentage, then goal difference, and the top team is returned.

## Dataset

German Bundesliga match results, seasons 2000 to 2010.

## What I would add next

The original plan also asked which teams were relegated, which season was the most competitive, and which month had the best football. Those are not built yet. They would sit on the same league table: rank the bottom teams for relegation, measure the points gap between first and second for competitiveness, and average goals per match by month.
