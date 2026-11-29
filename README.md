# Anime Data Science Portfolio

This is my data science portfolio based on an anime dataset from Kaggle.

The project looks at anime scores, popularity, genres, episodes and release years. I am using Python to prepare the data, explore it and apply different machine learning techniques.

## Project aims

- Prepare and clean the anime dataset.
- Explore the main features and look for patterns in the data.
- Investigate the relationship between the number of ratings and anime scores.
- Test whether other anime features can help identify highly rated anime.
- Use clustering to look for groups of anime with similar features.
- Evaluate the models and explain their limitations.

## Dataset

The dataset is from Kaggle:

[Top Popular Anime Dataset](https://www.kaggle.com/datasets/tanishksharma9905/top-popular-anime)

The original dataset is kept separate from the cleaned version. The data preparation notebook creates the cleaned dataset which is then used in the other notebooks.

## Tools used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Notebooks

The notebooks are intended to follow the project in order.

| Notebook | Description |
|---|---|
| [Data preparation](notebooks/data_preparation.ipynb) | Checks the dataset, handles duplicate records, cleans text columns, converts numeric values and dates, and saves the cleaned data. |
| [Exploratory analysis](notebooks/exploratory_analysis.ipynb) | Explores missing values, scores, anime types, genres, release years, popularity and episode counts. |
| [Linear regression](notebooks/linear_regression.ipynb) | Investigates whether the number of ratings is related to an anime's average score. |
| [Logistic regression](notebooks/logistic_regression.ipynb) | Tests whether anime features can help identify titles with a score of 7.5 or higher. |
| [K-Means clustering](notebooks/kmeans.ipynb) | Uses score, popularity, episode count and release year to group similar anime. |

| [Decision Tree](notebooks/decision_tree.ipynb) | Predicts whether an anime has a score of 7.5 or higher and shows which features the model uses. |

## How to run the project

1. Download or clone this repository.
2. Install the required Python packages:

```bash
pip install -r requirements.txt
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Start with `data_preparation.ipynb`, then run the other notebooks.

The notebooks use relative file paths, so keep the folder structure the same when running them.

## Documentation

The project proposal, sources and development diary are in the `documentation` folder.

- [Project proposal](documentation/Data%20Science%20Project%20Proposal.docx)
- [Sources](documentation/sources.md)
- [Development diary](documentation/development_diary.md)

## Current progress

The data preparation, exploratory analysis, linear regression, logistic regression, K-Means and Decision Tree notebooks are in the repository. The final conclusions and project report still need to be checked and completed.
