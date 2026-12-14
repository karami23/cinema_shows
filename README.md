# Cinema Shows Data Analysis

A Data Analysis Project Using Python, Pandas, NumPy, and Matplotlib

## 📌 Project Overview

This project focuses on analyzing cinema showtime data to gain insights into ticket sales, revenue, hall occupancy, and cinema performance.

The main objective is to transform raw cinema data into meaningful insights that can support business decisions, identify sales patterns, evaluate hall performance, and improve advertising strategies.

The analysis is performed at the individual showtime level, allowing different aspects of cinema operations to be examined across halls, films, genres, dates, and starting hours.

## 🎯 Project Objectives

The project explores several key areas of cinema business performance:

- **Ticket Sales Analysis:** Examining ticket sales across different halls, films, genres, and showtimes.
- **Revenue Analysis:** Calculating actual ticket revenue while considering discounts and comparing financial performance.
- **Hall Occupancy Analysis:** Evaluating seat occupancy rates and identifying high-performing and underperforming showtimes.
- **Genre Performance:** Comparing genres based on their overall ticket sales and weighted occupancy rates.
- **Sales Distribution:** Using statistical measures such as median and the 75th percentile to understand ticket sales patterns.
- **Showtime Performance:** Identifying popular showtimes and analyzing differences in performance between starting hours.
- **Capacity Utilization:** Calculating empty seats and estimating additional revenue potential from unused capacity.
- **Advertising Strategy:** Identifying eligible cinema halls and suitable starting hours for targeted advertising campaigns.

## 🛠️ Technologies & Libraries

- **Python** – Main programming language
- **Pandas** – Data cleaning, manipulation, grouping, and aggregation
- **NumPy** – Numerical computations, statistical analysis, and conditional operations
- **Matplotlib** – Data visualization and exploratory analysis
- **Jupyter Notebook** – Interactive data analysis environment

## 📊 Key Analysis Techniques

Throughout the project, several data analysis techniques are applied:

- Data inspection and exploration
- Grouping and aggregation using `groupby()` and `agg()`
- Data reshaping and summarization using `pivot_table()`
- Conditional filtering and data selection
- Statistical calculations including mean, median, and percentiles
- NumPy operations such as `where()` and `percentile()`
- Time-based analysis
- Ranking and comparative analysis
- Bar charts, line charts, scatter plots, and histograms
- Identifying trends, outliers, and performance differences

## 📁 Dataset

The dataset contains cinema showtime records, where each row represents an individual showtime.

The main attributes include:

- `show_id` – Showtime identifier
- `show_date` – Showtime date
- `month` – Showtime month
- `start_hour` – Showtime starting hour
- `film` – Film title
- `genre` – Film genre
- `hall` – Cinema hall
- `capacity` – Total available seats
- `sold` – Number of tickets sold
- `price` – Ticket price
- `discount_pct` – Applied discount percentage
- `income` – Showtime revenue
- `occupancy` – Hall occupancy percentage

## 💡 Business Insights

The analysis is designed to answer practical business questions, including:

- Which films and genres generate the highest ticket sales and revenue?
- Which cinema halls perform best in terms of occupancy?
- Which showtimes have the highest sales relative to their hall's performance?
- Which genres are meeting the target occupancy rate?
- How much unused seating capacity is available?
- Which eligible cinema hall offers the greatest advertising opportunity?
- During which starting hours could targeted advertising potentially be most effective?

## 📂 Project Structure

```text
cinema_shows/
│
├── data/
│   └── raw/
│       └── cinema_shows (1).csv
│
├── notebooks/
│   └── data.ipynb
│
├── .gitignore
└── README.md
```

## 🚀 Project Goal

This project demonstrates practical data analysis skills through a real-world business scenario. It combines data manipulation, numerical analysis, statistical methods, and visualization to extract actionable insights from cinema operations data.