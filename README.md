# Netflix Content Analysis - Exploratory Data Analysis

## Project Overview

This project performs an Exploratory Data Analysis (EDA) on the Netflix titles dataset to understand content growth, genre distribution, country-wise contribution, ratings, release trends, movie duration patterns, and TV show season distribution.

The goal is to identify patterns in Netflix’s content library that can help understand how the platform has evolved over time and what types of content dominate its catalog.

---

## Business Objective

Netflix wants to understand:

- How its content library has grown over the years
- Which countries contribute the most content
- Which genres are most common
- What type of audience the content is mainly targeted toward
- How movie durations and TV show seasons are distributed
- Whether there are seasonal patterns in content additions

---

## Dataset

The dataset contains information about Netflix movies and TV shows, including:

- Show ID
- Title
- Type
- Director
- Cast
- Country
- Date Added
- Release Year
- Rating
- Duration
- Listed In / Genre
- Description

---

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Data Cleaning and Preprocessing

The following preprocessing steps were performed:

- Checked dataset structure and data types
- Identified missing values
- Handled null values in key columns
- Cleaned and prepared columns for analysis
- Standardized the dataset for visual exploration

---

## Exploratory Analysis Performed

### 1. Dataset Understanding
- Shape of the dataset
- Column data types
- Missing value analysis
- Duplicate and unique value checks

### 2. Content Growth Analysis
- Number of titles added over the years
- Movies vs TV show trends
- Content growth by release year

### 3. Geographic Analysis
- Top countries contributing content to Netflix
- Country-wise distribution of titles

### 4. Genre Analysis
- Most common genres
- Genre distribution across movies and TV shows

### 5. Audience and Rating Analysis
- Rating distribution
- Content targeted toward different age groups

### 6. Duration Analysis
- Movie duration distribution
- TV show season distribution

### 7. Seasonality Analysis
- Monthly content additions
- Patterns in content uploads across the year

---

## Key Insights

- Netflix saw strong content growth starting around 2015, with a peak around 2019–2020.
- In 2021, TV shows slightly overtook movies in new releases, showing a shift toward episodic content.
- The United States remains the dominant contributor of content, while India has emerged as a major growth market.
- Drama, International Movies, and Comedy are among the most common genres.
- A large part of the catalog is aimed at adults and teenagers.
- Movies are typically around 90–110 minutes long.
- Most TV shows are single-season titles.
- Content additions are strongest in July and December, with a noticeable dip in February.

---

## Recommendations

- Increase family-friendly and children’s content to broaden audience coverage.
- Invest more in regional originals, especially in high-growth markets like India.
- Use seasonal release timing more strategically in lower-volume months.
- Explore additional data such as user watch history, ratings, and engagement metrics for deeper recommendation analysis.

---

## Repository Structure

```text
Netflix-EDA/
│
├── README.md
├── netflix_pynb.ipynb
