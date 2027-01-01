# Bundesliga Analysis with PySpark

## What it does

Finds the champion of the German Bundesliga for every season from 2000 to 2010.

## How it works

- The match file is uploaded to Databricks storage.
- Only the German first division is kept, seasons 2000 to 2010.
- Every match is marked as a home win, an away win or a draw.
- Each team's home record and away record are counted separately: wins, losses, draws and goals.
- The two are joined into one table per season, with goals scored, goals against, goal difference, win percentage and points.
- Each season is sorted by points, then goal difference, and the top team is the champion.

## Dataset

German Bundesliga match results, seasons 2000 to 2010.

## What I would add next

Which teams finished at the bottom of each season, which season had the closest race at the top, and which month had the most goals per match.
