# **🔹PROJECT 03: NETFLIX DATA CLEANING AND ANALYSIS**

### **📂PROJECT OVERVIEW**
This project focuses on cleaning and analyzing the Netflix Movies and TV Shows dataset using Python. The main objective is to perform data cleaning, exploratory data analysis (EDA), and data visualization to discover meaningful insights.

---

### **🎯OBJECTIVES**
* Analyze Netflix Movies and TV Shows data.
* Identify and handle missing values.
* Check duplicate records.
* Explore content distribution by country and genre.
* Analyze release years and content addition trends.
* Visualize important findings.

---

### **🛠️TOOLS AND TECHNOLOGIES**
* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

### **DATASET INFORMATION**
* **Dataset Name:** Netflix Movies and TV Shows
* **Original Records:** 8,807
* **Total Columns:** 12
* **Cleaned Records:** 8,790

---

### **DATASET COLUMNS**
* `show_id`
* `type`
* `title`
* `director`
* `cast`
* `country`
* `date_added`
* `release_year`
* `rating`
* `duration`
* `listed_in`
* `description`

---

### **DATA CLEANING**

**1. Missing Values Handling**
* Replaced missing `director`, `cast`, and `country` values with `"Unknown"`.
* Removed rows with missing `date_added`, `rating`, and `duration`.

**2. Duplicate Records**
* Checked duplicate records.
* No duplicate rows were found.

**3. Data Verification**
* Verified the cleaned dataset.
* All remaining columns had zero missing values.

---

### **EXPLORATORY DATA ANALYSIS (EDA)**

**1. Movies vs TV Shows**
Analyzed the distribution of Movies and TV Shows.

**2. Top 10 Countries**
Identified the countries with the highest Netflix content.

**3. Release Year Analysis**
Analyzed Netflix titles according to their release years.

**4. Genre Analysis**
Identified the most popular content genres.

**5. Directors Analysis**
Identified the top 10 directors based on title counts.

**6. Movie Duration Analysis**
Calculated average, shortest, and longest movie durations.

**7. TV Shows Seasons Analysis**
Analyzed the average and maximum number of seasons.

**8. Content Added by Year**
Identified the year with the highest number of added titles.

---

### **KEY FINDINGS AND INSIGHTS**

| Metric | Result |
| :--- | :--- |
| Total Titles | 8,790 |
| Movies | 6,126 |
| TV Shows | 2,664 |
| Top Country | United States |
| Top Genre | International Movies |
| Top Director | Rajiv Chilaka |
| Average Movie Duration | 99.58 Minutes |
| Average TV Show Seasons | 1.75 |
| Maximum Seasons | 17 |
| Highest Content Added Year | 2019 |

---

### **DATA VISUALIZATION**
Created visualizations using Matplotlib and Seaborn:
* Movies vs TV Shows Bar Chart
* Top 10 Countries Bar Chart
* Release Year Line Chart
* Top 10 Genres Bar Chart
* Top 10 Directors Bar Chart
* Movies vs TV Shows Yearly Trend
* TV Shows Seasons Bar Chart
* Content Added by Year Bar Chart

---

### **PROJECT FILES**
* `Data_Cleaning_Analysis.ipynb` – Complete Python analysis.
* `netflix_titles.csv` – Dataset used for the project.
* `README.md` – Project documentation.

---

### **CONCLUSION**
Successfully completed Netflix Data Cleaning and Exploratory Data Analysis using Python. The project provided useful insights into Netflix content distribution, popular genres, top countries, directors, movie durations, and TV Show seasons.

---

### **PROJECT DETAILS**
* **Internship:** Oasis Infobyte
* **Task:** Task 3 – Data Cleaning
* **Domain:** Data Analytics
* **Status:** Completed

---
