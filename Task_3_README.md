📊 Netflix Data Cleaning and Exploratory Data Analysis (EDA)

📌 Project Overview

This project focuses on Data Cleaning and Exploratory Data Analysis (EDA) of the Netflix Movies and TV Shows dataset using Python. The main objective is to clean the dataset, handle missing values, explore content distribution, identify trends, and generate meaningful business insights through data analysis and visualization.

🎯 Project Objectives

- Understand and explore the Netflix dataset.
- Identify and handle missing values.
- Check and remove duplicate records if present.
- Analyze Movies and TV Shows distribution.
- Identify top content-producing countries.
- Explore popular genres and directors.
- Analyze movie durations and TV show seasons.
- Visualize Netflix content trends over the years.

🛠️ Tools & Technologies

- Python – Programming language
- Jupyter Notebook – Development environment
- Pandas – Data manipulation and cleaning
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Seaborn – Statistical data visualization

📂 Dataset Description

The project uses the Netflix Movies and TV Shows Dataset, which contains information about Netflix titles.

Dataset Columns:

- show_id
- type
- title
- director
- cast
- country
- date_added
- release_year
- rating
- duration
- listed_in
- description

Original Dataset Size: 8,807 Rows × 12 Columns

🔄 Project Workflow

1. Data Loading and Exploration

- Imported required Python libraries.
- Loaded the Netflix dataset using Pandas.
- Checked dataset dimensions and structure.
- Explored statistical information.

2. Data Cleaning

- Identified missing values in different columns.
- Replaced missing Director, Cast, and Country values with "Unknown".
- Removed records with missing Date Added, Rating, and Duration.
- Checked duplicate records.
- Verified the cleaned dataset.

3. Exploratory Data Analysis (EDA)

Performed analysis on:

- Movies vs TV Shows distribution.
- Top 10 countries by Netflix content.
- Content released by year.
- Most popular genres.
- Top 10 directors.
- Movies and TV Shows release trends.
- Average movie duration.
- TV Shows season distribution.
- Netflix content added by year.

4. Data Visualization

Created visualizations using Matplotlib and Seaborn:

- Movies vs TV Shows Bar Chart.
- Top 10 Countries Bar Chart.
- Netflix Content Release Year Trend.
- Top 10 Genres Bar Chart.
- Top 10 Directors Bar Chart.
- Movies vs TV Shows Yearly Trend.
- TV Shows Seasons Distribution.
- Netflix Content Added by Year Chart.

📈 Key Findings & Insights

Analysis| Result
Total Cleaned Titles| 8,790
Total Movies| 6,126
Total TV Shows| 2,664
Top Content Country| United States
Top Genre| International Movies
Top Director| Rajiv Chilaka
Average Movie Duration| 99.58 Minutes
Average TV Show Seasons| 1.75
Maximum TV Show Seasons| 17
Highest Content Added Year| 2019

🔍 Important Insights

1. Movies represent a larger share of Netflix content than TV Shows.
2. The United States has the highest number of titles, followed by India.
3. International Movies is the most common genre.
4. Rajiv Chilaka has the highest number of titles among the analyzed directors.
5. The average movie duration is approximately 100 minutes.
6. Most TV Shows have only one season.
7. Netflix added the highest number of titles in 2019.

📁 Project Structure

Task-3-Data-Cleaning/
│
├── Data_Cleaning_Analysis.ipynb
├── netflix_titles.csv
└── README.md

💡 Skills Gained

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Handling Missing Values
- Data Manipulation
- Data Aggregation
- Data Visualization
- Python Programming
- Analytical Thinking

📝 Conclusion

This project provided practical experience in cleaning and analyzing real-world data using Python. Through Exploratory Data Analysis and visualization, meaningful insights were identified about Netflix content distribution, genres, countries, directors, movie durations, and TV show seasons.

The project strengthened my understanding of Python, Pandas, NumPy, Matplotlib, Seaborn, and Data Analytics.

---

Project: Oasis Infobyte Internship – Task 3
Domain: Data Analytics
Status: Completed ✅
