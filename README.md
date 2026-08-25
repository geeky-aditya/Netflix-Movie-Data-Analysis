# Netflix-Movie-Data-Analysis
Netflix movie data analysis using Python, Pandas, Matplotlib and Seaborn.
# 🎬 Netflix Movie Data Analysis using Python

## 📌 Overview

This project presents an exploratory data analysis of Netflix movie data using **Python, Pandas, Matplotlib, and Seaborn**. The analysis focuses on identifying patterns in movie genres, popularity, ratings, and release years.

The project involves data cleaning, transformation, exploratory analysis, and visualization to answer several analytical questions about the dataset.

---

## 🎯 Objectives

* Clean and prepare the Netflix movie dataset for analysis.
* Analyze the distribution of movie genres.
* Categorize movies based on their average ratings.
* Identify the most and least popular movies.
* Analyze movie release trends over the years.
* Compare popularity across different genres.
* Identify the most popular movies in the dataset.
* Present findings using clear and informative visualizations.

---

## 🛠️ Technologies Used

* **Python**
* **Jupyter Notebook**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**

---

## 📊 Dataset

The dataset contains information about **9,827 movies** and initially includes **9 columns**:

| Column              | Description                    |
| ------------------- | ------------------------------ |
| `Release_Date`      | Year of movie release          |
| `Title`             | Movie title                    |
| `Overview`          | Movie description              |
| `Popularity`        | Popularity score               |
| `Vote_Count`        | Number of votes                |
| `Vote_Average`      | Average movie rating           |
| `Original_Language` | Original language of the movie |
| `Genre`             | Movie genre or genres          |
| `Poster_Url`        | Movie poster URL               |

During data cleaning, unnecessary columns were removed and the `Release_Date` column was converted to extract the release year.

The `Genre` column was also split and exploded so that each genre could be analyzed separately.

---

## 🧹 Data Cleaning & Preparation

The following preprocessing steps were performed:

* Checked the structure and dimensions of the dataset.
* Checked for missing values.
* Checked for duplicate records.
* Converted `Release_Date` into a year value.
* Removed columns that were not required for the analysis.
* Categorized `Vote_Average` into four groups:

  * `not_popular`
  * `below_avg`
  * `average`
  * `popular`
* Split comma-separated genres.
* Used `explode()` to create one genre per row.
* Converted the `Genre` column into a categorical data type.
* Examined the distribution and outliers in the `Popularity` column.

---

# 📈 Business Questions & Analysis

## 1. What is the most frequent genre in the dataset?

Drama is the most frequently occurring genre in the dataset, appearing **3,715 times** among the 19 different genres.

![Genre Distribution](images/genre_distribution.png)

---

## 2. Which genre has the highest number of popular movies?

Approximately **25.5%** of the dataset falls into the `popular` Vote_Average category, representing **6,520 genre rows** after genre expansion.

Among the popular category, **Drama** has the highest representation, accounting for more than **18.5%** of the popular genre entries.

![Vote Average Distribution](images/vote_average_distribution.png)

---

## 3. Which movie has the highest popularity and what is its genre?

**Spider-Man: No Way Home** has the highest popularity score in the dataset, with a popularity score of **5083.954**.

Its genres are:

* Action
* Adventure
* Science Fiction

---

## 4. Which movie has the lowest popularity and what is its genre?

The analysis identifies **The United States vs. Billie Holiday** as the movie with the lowest popularity score in the dataset.

The movie's genre information was analyzed using the genre-level dataset created during preprocessing.

---

## 5. Which year has the most filmed movies?

The year **2020** has the highest number of movie releases in the dataset.

![Release Year Distribution](images/release_year_distribution.png)

---

## 6. Which genres have the highest average popularity?

The **Adventure** genre has the highest average popularity among the genres analyzed.

![Genre Popularity](images/genre_popularity.png)

---

## 7. What are the 10 most popular movies?

The analysis identifies the **top 10 movies based on their popularity scores**, with **Spider-Man: No Way Home** ranking first.

![Top Popular Movies](images/top_10_popular_movies.png)

---

# 🔎 Key Findings

* **Drama** is the most frequently occurring genre.
* A significant portion of the dataset falls into the **popular** Vote_Average category.
* **Spider-Man: No Way Home** has the highest popularity score.
* **2020** has the highest number of movie releases in the dataset.
* **Adventure** has the highest average popularity among the analyzed genres.
* Genre-level analysis provides useful insight into the distribution and popularity of different movie categories.

---

# 📁 Project Structure

```text
Netflix-Movie-Data-Analysis/
│
├── netflix_data_analysis.ipynb
├── netflix_movies.csv
├── README.md
│
└── images/
    ├── genre_distribution.png
    ├── vote_average_distribution.png
    ├── release_year_distribution.png
    ├── genre_popularity.png
    └── top_10_popular_movies.png
```

---

# 🚀 How to Run the Project

1. Clone or download this repository.
2. Open `netflix_data_analysis.ipynb` in Jupyter Notebook or VS Code.
3. Make sure the dataset is in the same project directory.
4. Install the required libraries if necessary:

```bash
pip install pandas numpy matplotlib seaborn
```

5. Run the notebook cells sequentially.

---

# 📌 Conclusion

This project demonstrates how Python-based data analysis can be used to explore and understand movie data. Through data cleaning, transformation, statistical analysis, and visualization, several patterns were identified regarding genres, ratings, popularity, and release years.

The project provides practical experience with **Pandas, data preprocessing, exploratory data analysis, and data visualization**, forming a complete beginner-to-intermediate Python data analytics project.
