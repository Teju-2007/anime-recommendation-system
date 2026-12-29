
# Anime Recommendation System

An ongoing machine learning project focused on exploring anime data and developing a content-based recommendation system using Python.

The project aims to recommend anime based on genre preferences by analysing genre similarities and eventually applying multi-hot encoding and similarity measures.

**Project Status:** 🚧 In Progress

---

## 1. Project Overview

This project started with an anime dataset containing information about anime titles, genres, ratings, episodes, studios, producers, and other attributes.

The initial phase focuses on Exploratory Data Analysis (EDA) to understand the dataset, identify patterns, investigate missing values, and prepare the data for building a recommendation engine.

The ultimate goal is to develop a content-based recommendation system that suggests anime based on their genre similarities.

## 2. Dataset

- **Source:** Kaggle
- **Dataset Link:** [https://www.kaggle.com/datasets/tanishksharma9905/top-popular-anime]
- **Initial Dataset Shape:** 28,825 rows × 17 columns

### Features

The dataset contains the following columns:

- `id`
- `name`
- `genres`
- `type`
- `episodes`
- `status`
- `aired_from`
- `aired_to`
- `duration_per_ep`
- `score`
- `scored_by`
- `rank`
- `rating`
- `studios`
- `producers`
- `trailer`
- `synopsis`

## 3. Work Completed

### Exploratory Data Analysis

- Inspected dataset dimensions, columns, and data types.
- Examined missing values across all features.
- Investigated duplicate records and repeated anime names.
- Analysed numerical features using descriptive statistics.
- Explored categorical features and their distributions.

### Genre Analysis

- Identified individual genres from multi-genre entries.
- Used `split()` and `explode()` to separate genre combinations.
- Analysed individual genre frequencies.
- Investigated the difference between complete genre combinations and individual genre occurrences.

### Rating and Popularity Analysis

- Identified highly rated anime.
- Identified the most popular anime based on the number of users who rated them.
- Compared highly rated anime with the most popular anime.
- Investigated score distributions across anime types.
- Calculated genre-wise average and median scores.

### Genre-wise Statistics

Combined genre statistics to examine:

- Total anime associated with each genre.
- Number of anime with available scores.
- Average genre score.
- Percentage of anime with available scores.

## 4. Key Findings

Some interesting observations from the exploratory analysis:

| Analysis | Finding |
|---|---|
| Most frequent individual genre | Comedy |
| Comedy genre occurrences | 7,631 |
| Highest average genre score | Award Winning (7.30) |
| Highest average among genres with at least 500 scored anime | Mystery (6.98) |
| Highest score availability | Hentai (99.05%) |
| Lowest score availability | Avant Garde (56.19%) |

**Note:** Genre frequencies count individual genre occurrences, whereas complete genre combinations are treated as separate values when using `value_counts()` directly on the original genre column.

These findings are descriptive observations from this dataset and do not establish that a particular genre causes higher ratings.

## 5. Data Preparation

The dataset initially contained 6,069 missing values in the `genres` column.

Instead of removing these records, missing genre values were replaced with a special label:

`Unknown`

This preserves the original anime records without assigning fabricated genre information.

The `Unknown` category will be handled separately during recommendation development so that missing genre information does not create artificial similarities.

## 6. Technologies Used

- **Python** – Programming language
- **Jupyter Notebook** – Development environment
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical computing

Additional libraries will be introduced as the recommendation system develops.

## 7. Planned Development

The next stages of the project include:

1. Further preparation and cleaning of genre data.
2. Multi-hot encoding of individual anime genres.
3. Representing anime titles as numerical feature vectors.
4. Calculating similarity between anime using appropriate similarity measures.
5. Developing a content-based recommendation engine.
6. Evaluating and testing recommendation quality.
7. Improving the recommendation system with additional features where appropriate.

## 8. Current Progress

The initial exploratory data analysis is complete, and the project is moving towards feature engineering and recommendation development.

This repository will be updated as the project progresses.

---

**Author:** Tejaveni Chillapalli

**Project Type:** Independent AI/ML Project
