PROJECT 03: NETFLIX DATA CLEANING AND ANALYSIS

1. Project Overview

This project focuses on Data Cleaning and Exploratory Data Analysis (EDA) of the Netflix Movies and TV Shows dataset using Python. The objective is to clean the dataset, identify patterns, analyze content distribution, and generate meaningful insights through data visualization.

2. Project Objectives

- To explore the Netflix dataset.
- To identify and handle missing values.
- To check duplicate records.
- To analyze Movies and TV Shows distribution.
- To identify top content-producing countries.
- To analyze popular genres and directors.
- To explore movie duration and TV Show seasons.
- To visualize Netflix content trends.

3. Tools & Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

4. Dataset Information

The dataset contains information about Netflix Movies and TV Shows.

Original Dataset: 8,807 Rows × 12 Columns

Dataset Columns

1. show_id
2. type
3. title
4. director
5. cast
6. country
7. date_added
8. release_year
9. rating
10. duration
11. listed_in
12. description

5. Data Cleaning Process

Step 1: Data Loading

- Imported required Python libraries.
- Loaded the dataset using Pandas.

Step 2: Data Exploration

- Checked dataset shape.
- Examined column names and data types.
- Generated statistical summaries.

Step 3: Missing Values Handling

- Replaced missing Director, Cast, and Country values with "Unknown".
- Removed rows with missing Date Added, Rating, and Duration.

Step 4: Duplicate Records

- Checked duplicate records.
- No duplicate rows were found.

6. Exploratory Data Analysis (EDA)

The following analyses were performed:

1. Movies vs TV Shows Analysis

Analyzed the distribution of Movies and TV Shows available on Netflix.

2. Top 10 Countries Analysis

Identified the countries contributing the highest number of Netflix titles.

3. Release Year Analysis

Explored Netflix content distribution across different release years.

4. Genre Analysis

Identified the most common Netflix content genres.

5. Top 10 Directors Analysis

Identified directors with the highest number of titles.

6. Movie Duration Analysis

Calculated average, shortest, and longest movie durations.

7. TV Shows Seasons Analysis

Analyzed average seasons and the distribution of TV Shows by seasons.

8. Content Added by Year

Identified the years in which Netflix added the most content.

7. Data Visualization

Created the following visualizations using Matplotlib and Seaborn:

- Movies vs TV Shows Bar Chart
- Top 10 Countries Bar Chart
- Netflix Content Release Year Line Chart
- Top 10 Genres Bar Chart
- Top 10 Directors Bar Chart
- Movies vs TV Shows Yearly Trend
- TV Shows Seasons Bar Chart
- Netflix Content Added by Year Bar Chart

8. Key Findings & Insights

Metric| Result
Total Cleaned Titles| 8,790
Total Movies| 6,126
Total TV Shows| 2,664
Top Country| United States
Top Genre| International Movies
Top Director| Rajiv Chilaka
Average Movie Duration| 99.58 Minutes
Average TV Show Seasons| 1.75
Maximum TV Show Seasons| 17
Highest Content Added Year| 2019

Important Insights

1. Movies account for a larger share of Netflix content than TV Shows.
2. The United States has the highest number of Netflix titles.
3. International Movies is the most common genre.
4. Rajiv Chilaka has the highest number of titles among the analyzed directors.
5. The average movie duration is approximately 100 minutes.
6. Most TV Shows have only one season.
7. Netflix added the highest number of titles in 2019.

9. Project Files

- Data_Cleaning_Analysis.ipynb – Complete Python analysis and visualizations.
- netflix_titles.csv – Original Netflix dataset.
- README.md – Project documentation.

10. Skills Gained

- Python Programming
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Manipulation
- Missing Values Handling
- Data Visualization
- Pandas and NumPy
- Matplotlib and Seaborn
- Analytical Thinking

11. Conclusion

Successfully performed data cleaning and Exploratory Data Analysis on the Netflix dataset using Python. Identified meaningful insights related to content distribution, countries, genres, directors, movie durations, and TV Show seasons.

This project helped strengthen practical knowledge of Python, Data Analytics, Data Cleaning, and Data Visualization.

---

Project Details

- Internship: Oasis Infobyte
- Task: Task 3 – Data Cleaning
- Domain: Data Analytics
- Status: Completed
