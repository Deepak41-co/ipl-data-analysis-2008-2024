# 🏏 IPL Data Analysis (2008–2024)

## 📌 Project Overview

This project performs exploratory data analysis on IPL match and ball-by-ball datasets covering seasons from 2008 to 2024. The notebook focuses on data cleaning, preprocessing, dataset merging, and statistical visual analysis of matches, teams, and scoring trends.

The analysis is purely descriptive and visualization-driven — no predictive modeling is performed.

## 🎯 Objectives

Clean and standardize IPL match and delivery datasets

Handle missing values and data type issues

Merge match-level and ball-level data

Generate season-wise, team-wise, and performance-based summaries

Create visualizations to understand trends and distributions

## 📂 Datasets Used

Two CSV datasets are used:

matches.csv — match-level information (season, teams, venue, result, winner, etc.)

deliveries.csv — ball-by-ball delivery data (runs, wickets, batsman, bowler, etc.)

These datasets are loaded separately and later merged using match identifiers.

## 🛠 Tools & Libraries

Python

pandas

numpy

matplotlib

seaborn

## 🔧 Data Preparation Steps:

### Matches Dataset:

    Loaded match dataset and inspected structure

    Checked missing values column-wise

    Filled missing values using context-based replacements:

        Method → "Not D/L"

        City → filled based on venue (e.g., Dubai, Sharjah where applicable)

        Result margin → 0

        Winner → "No Winner"

        Player of match → "No Award"

        Target runs / overs → 0

    Verified missing values after treatment

    Checked and corrected data types

    Standardized team names

### Deliveries Dataset:

    Checked missing values

    Filled missing values in selected columns

    Verified post-cleaning null counts

    Checked and corrected data types

    Standardized team names

## 🔗 Dataset Merging

Renamed id column in matches dataset to match_id

Performed inner join between matches and deliveries datasets on match_id

Verified:

Shape of merged dataset

Column structure

Data types

Summary statistics

Checked for duplicate rows

Verified whether any matches were missing after merge

## 📊 Analysis Performed

The notebook includes grouped aggregations and visualizations for:

### Season-Based Analysis:

    Matches played per season

    Total runs scored per season

    Season-wise scoring trend visualization

### Team-Based Analysis:

    Total matches played by each team

    Matches won by each team

    Team comparison charts

### General Dataset Exploration:

    Column inspection

    Statistical summaries

    Distribution-style visualizations using bar and line charts

## 📈 Visualizations

The project uses:

Bar charts

Horizontal bar charts

Line charts

Visualizations are used to present:

Season trends

Team participation

Win counts

Run totals

## ▶️ How to Run

Clone the repository

Install Requirements: pip install -r requirements.txt

Place datasets inside a datasets folder

Open ipl_analysis.ipynb

Run cells sequentially

## 📌 Project Scope

This project focuses on exploratory and descriptive analysis only.

No machine learning models or predictions are included.

All insights are based strictly on available dataset fields and computed aggregates.
