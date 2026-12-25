# ⚽ FootballIQ — Football Data Analytics

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## 📌 Project Overview

FootballIQ is a data analytics project aimed at uncovering meaningful insights from football statistics using Python, exploratory data analysis, statistical metrics and data visualization.

Rather than relying solely on traditional statistics such as total goals and assists, this project evaluates players based on their attacking efficiency relative to their playing time.

## 🎯 Project Objectives

- Identify the most efficient attacking players.
- Compare player performance beyond total goals and assists.
- Analyse the relationship between playing time and attacking contributions.
- Develop meaningful performance metrics through feature engineering.
- Communicate insights through effective data visualizations.

## 📊 Player Attacking Efficiency Analysis

The analysis focuses on player appearance records to evaluate individual attacking performance.

### Performance Metrics

| Metric                    | Formula                                   |
| ------------------------- | ----------------------------------------- |
| Goal Contributions        | Goals + Assists                           |
| Goals per 90              | (Goals / Minutes Played) × 90             |
| Assists per 90            | (Assists / Minutes Played) × 90           |
| Goal Contributions per 90 | ((Goals + Assists) / Minutes Played) × 90 |

These metrics allow players with different amounts of playing time to be compared on a more consistent basis.

### Data Processing Pipeline

1. Dataset loading using Pandas.
2. Handling missing and invalid values.
3. Filtering relevant player statistics.
4. Aggregating individual player performances.
5. Feature engineering and metric calculation.
6. Filtering players based on playing time.
7. Ranking players by attacking efficiency.
8. Data visualization and interpretation.

## 📈 Attacking Efficiency Visualization

![Attacking Efficiency](visualizations/attacking_efficiency.png)

### Understanding the Visualization

- **X-axis:** Goals scored per 90 minutes.
- **Y-axis:** Assists provided per 90 minutes.
- **Marker size:** Total minutes played.
- **Marker colour:** Goal contributions per 90 minutes.
- **Annotations:** Top 10 players based on attacking efficiency.

The visualization helps identify prolific goal scorers, creative playmakers and players who excel in both areas.

## 🏆 Key Findings

Based on the processed dataset and applied filtering criteria:

| Rank | Player             | Goal Contributions per 90 |
| ---- | ------------------ | ------------------------: |
| 1    | Lionel Messi       |                     1.366 |
| 2    | Kylian Mbappé      |                     1.211 |
| 3    | Cristiano Ronaldo  |                     1.191 |
| 4    | Erling Haaland     |                     1.184 |
| 5    | Zlatan Ibrahimović |                     1.136 |
| 6    | Neymar             |                     1.126 |
| 7    | Luis Suárez        |                     1.097 |
| 8    | Franculino         |                     1.090 |
| 9    | Sergio Agüero      |                     1.086 |
| 10   | Robert Lewandowski |                     1.079 |

### Key Insights

- Lionel Messi leads the analysed players in overall attacking contributions per 90 minutes.
- Erling Haaland demonstrates exceptional goal-scoring efficiency.
- Messi combines high goal-scoring efficiency with strong creative output.
- Franculino's inclusion demonstrates how normalized performance metrics can highlight emerging talent.
- Total goals alone do not necessarily determine a player's attacking efficiency.
- Normalizing statistics by playing time enables more meaningful performance comparisons.

These findings are specific to the dataset's coverage and applied filtering criteria and should not be interpreted as definitive all-time player rankings.

## 📂 Dataset

The project uses football datasets containing player, club, competition and match-level information.

| Dataset               | Description                          |
| --------------------- | ------------------------------------ |
| appearances.csv       | Individual player match performances |
| players.csv           | Player profiles and attributes       |
| clubs.csv             | Football club information            |
| club_games.csv        | Club-level match statistics          |
| games.csv             | Match information and results        |
| game_events.csv       | Match events                         |
| game_lineups.csv      | Player lineups                       |
| competitions.csv      | Football competition information     |
| countries.csv         | Country information                  |
| transfers.csv         | Player transfer records              |
| player_valuations.csv | Historical player market valuations  |
| national_teams.csv    | National team information            |

**Dataset Source:** [Insert original dataset link]

The current analysis primarily uses `appearances.csv`. Raw datasets are excluded from the repository due to their large file sizes.

## 📁 Project Structure

```
FootballIQ-Analytics/
│
├── datasets/
│   └── Football CSV datasets
│
├── visualizations/
│   └── attacking_efficiency.png
│
├── project1.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## 🛠️ Technologies Used

| Technology       | Purpose                             |
| ---------------- | ----------------------------------- |
| Python           | Core programming language           |
| Pandas           | Data manipulation and preprocessing |
| NumPy            | Numerical computations              |
| Matplotlib       | Data visualization                  |
| Jupyter Notebook | Exploratory data analysis           |
| Git & GitHub     | Version control                     |

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/ashu2506-py/FootballIQ-Analytics.git
```

### 2. Navigate to the project directory

```bash
cd FootballIQ-Analytics
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Prepare the datasets

Download the original datasets and place them inside the `datasets` directory.

### 5. Run the notebook

```bash
jupyter notebook
```

Open `project1.ipynb` and execute the cells sequentially.

## ⚠️ Limitations

- Results depend on the completeness and coverage of the dataset.
- Performance metrics do not account for differences in league difficulty, player positions or tactical roles.
- Players with limited playing time may produce misleading efficiency metrics.
- Goals and assists represent attacking output but do not capture a player's complete contribution.

## 👨‍💻 Author

**Ashutosh Kumar Singh**

B.Tech — Computer Science and Engineering (Artificial Intelligence)

Passionate about Artificial Intelligence, Data Analytics, Machine Learning and Software Development.

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github)](https://github.com/ashu2506-py)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/ashutosh25o6)

---

⭐ If you find this project interesting, consider starring the repository.

_Turning football statistics into meaningful insights._
