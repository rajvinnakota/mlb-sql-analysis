# MLB SQL Analysis

## Overview
This project analyzes Major League Baseball (MLB) data using SQL. The goal is to explore:
- Schools that produced MLB players
- Player career trajectories and longevity
- Team salary trends
- Player comparison metrics

All analyses are performed on a relational database built from historical MLB datasets.

---

## Project Structure
```
mlb-sql-analysis/
│── schema/                     # Table creation scripts
│    └── mlb_schema.sql
│
│── dataset/                    # Raw CSVs (Udemy or Kaggle source)
│    ├── players.csv
│    ├── schools.csv
│    ├── school_details.csv
│    └── salaries.csv
│
│── queries/                    # Organized by analysis part
│    ├── 01_school_analysis.sql
│    ├── 02_salary_analysis.sql
│    ├── 03_player_career.sql
│    └── 04_player_comparison.sql
│
│── README.md
```

---

## Database Schema

### Tables
**Players** – Player personal and career data  
**Schools** – Player-school mapping by year  
**school_details** – School names and locations  
**Salaries** – Player salary data by year and team  

Each table is defined in `schema/mlb_schema.sql`.

---

## Analysis Parts

### 1️⃣ School Analysis
- Count of schools producing players per decade  
- Top 5 schools producing the most players  
- Top 3 schools per decade by player count  

### 2️⃣ Salary Analysis
- Average team spending per year  
- Top 20% of teams by average annual salary  
- Cumulative team spending over time  
- First year each team surpassed $1B cumulative spending  

### 3️⃣ Player Career Analysis
- Player count  
- Age at debut, age at final game, career length  
- Teams played for in starting and ending years  
- Players who started and ended on the same team with careers over 10 years  

### 4️⃣ Player Comparison Analysis
- Players sharing birthdays  
- Team-wise batting hand percentages (right, left, both)  
- Trends in height and weight at debut over decades  

---

## How to Use
1. Load CSVs from `dataset/` into your SQL database.  
2. Run the table creation script:  
```sql
source schema/mlb_schema.sql;
```  
3. Execute the queries in `queries/` to generate analysis results.  

---

## Tools & Technologies
- **Database:** MySQL / MariaDB  
- **Language:** SQL  
- **Data Source:** MLB datasets (Udemy/Kaggle)  

---

## Author
Raj Vinnakota

