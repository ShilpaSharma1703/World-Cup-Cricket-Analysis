Read me file :
# Cricket World Cup 2023 Data Analysis (Python + EDA)
#Project Overview
This project performs an in-depth Exploratory Data Analysis (EDA) of the ICC Men’s Cricket World Cup 2023 using Python.
The goal is to extract meaningful insights about player performances, team success, and venue trends from match-level, batting, bowling, and player profile datasets.
The analysis was implemented using Google Colab with Python libraries such as Pandas, Matplotlib, and Plotly.

#Objectives
Identify top-performing batsmen and bowlers per match
Analyze consistent performers across the tournament
Study venue-wise trends and dominant teams
Analyze player roles (batsman, bowler, all-rounder) in impact performances
Practice real-world data cleaning and merging multiple datasets

#Dataset Description
The project uses the following CSV files:
match_schedule_results.csv
→ Match-level data (match number, date, venue, teams, winner)
batting_summary.csv
→ Player-wise batting performance per match
bowling_summary.csv
→ Player-wise bowling performance per match
world_cup_players_info.csv
→ Player profiles (team, batting style, bowling style, playing role)

#Tools & Technologies
Python
Pandas – Data cleaning and transformation
Matplotlib & Plotly – Data visualization
Google Colab – Interactive analysis
Jupyter Notebook – Project implementation

#Key Analysis Performed
1️.Data Cleaning & Preparation
Normalized column names to avoid KeyErrors
Checked missing values and duplicates
Ensured correct datatypes
Cleaned and merged datasets

2.Top Performers Analysis
Identified top scorer in each match
Identified top wicket taker in each match
Found players who appeared most frequently as top performers

3.Venue Analysis
Most matches hosted per venue
Dominant teams at different venues
Venue-wise match distribution

4️.Player Role Analysis
Merged match performance with player profiles
Studied which roles (batsman, bowler, all-rounder) appear most as impact players
Used top scorer per match as a proxy for Player of the Match

#Sample Insights
Certain batsmen appeared most frequently as top scorers
Some bowlers consistently dominated across matches
Batsmen and all-rounders contributed most as impact players
Specific venues hosted more matches and saw repeated team success
