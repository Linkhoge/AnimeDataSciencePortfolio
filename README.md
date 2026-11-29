# Anime Data Science Portfolio

This project looks at data about anime. I use Python to clean the data, make charts and try a few machine learning methods.

I wanted to look at things like anime scores, how many people rated each show, genres, episode counts and release years.

## What I am looking at

- Cleaning the original dataset.
- Looking at the data and making charts.
- Checking if anime with more ratings tend to have higher scores.
- Seeing if basic anime details can help identify shows with high scores.
- Grouping anime with similar details using K-Means.
- Checking how well the models work and where they fall short.

## Dataset

I got the data from Kaggle:

[Top Popular Anime Dataset](https://www.kaggle.com/datasets/tanishksharma9905/top-popular-anime)

The original data is kept in the project. The data preparation notebook makes a cleaned version for the other notebooks to use.

## Tools

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## Notebooks

Run the notebooks in this order:

| Notebook | What it does |
|---|---|
| [Data preparation](notebooks/data_preparation.ipynb) | Checks the data, removes duplicate IDs and fixes some columns. |
| [Exploratory analysis](notebooks/exploratory_analysis.ipynb) | Looks at scores, genres, anime types, release years and other details. |
| [Linear regression](notebooks/linear_regression.ipynb) | Checks if the number of ratings is related to the anime score. |
| [Logistic regression](notebooks/logistic_regression.ipynb) | Tries to predict if an anime score is 7.5 or higher. |
| [K-Means clustering](notebooks/kmeans.ipynb) | Groups anime that have similar scores, popularity, episode counts and release years. |
| [Decision Tree](notebooks/decision_tree.ipynb) | Uses basic anime details to predict if a score is 7.5 or higher. |

## How to run it

1. Download or clone this repository.
2. Install the packages:

~~~bash
pip install -r requirements.txt
~~~

3. Start Jupyter:

~~~bash
jupyter notebook
~~~

4. Open the notebooks and run them in the order above.

Keep the folder names the same because the notebooks use relative file paths.

## Documentation

The documentation folder contains the project proposal, sources and development diary.

- [Project proposal](documentation/Data%20Science%20Project%20Proposal.docx)
- [Sources](documentation/sources.md)
- [Development diary](documentation/development_diary.md)

## Progress

The notebooks for data cleaning, exploration and the different models are in the repository. I still need to check the final results and finish the project report.
