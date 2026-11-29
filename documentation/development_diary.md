# Development Diary

This is my development diary for the anime data science project. I will use it to keep track of the work and what still needs to be done.

## Earlier project work

The dates for most of this work are not shown in the GitHub history, so I have kept these as general notes.

### Data preparation

**Work completed:**
- Loaded the anime dataset and checked the columns and missing values.
- Removed duplicate anime IDs and cleaned some of the data.
- Saved a cleaned version of the dataset.

**Problems or things I had to look at:**
- Some columns had missing values.
- Some values needed to be changed into numeric formats.

**Completed:** The cleaned dataset is used by the other notebooks.

### Linear regression

**Work completed:**
- Looked at the relationship between the number of ratings and anime scores.
- Used a log transformation on the number of ratings.
- Trained a linear regression model and compared it with a baseline.

**Problems or things I had to look at:**
- The model did not explain all the differences in anime scores.

**Completed:** The notebook includes the model results and limitations.

### Logistic regression

**Work completed:**
- Created a target to identify anime with a score of 7.5 or higher.
- Tested different feature groups using logistic regression.
- Evaluated the model using precision, recall, F1 and ROC AUC.

**Problems or things I had to look at:**
- The classes are not evenly balanced, so accuracy is not enough on its own.
- I needed to make sure the score was not included as an input feature.

**Completed:** The notebook includes the model evaluation and limitations.

### K-Means clustering

**Work completed:**
- Selected features for clustering and scaled the data.
- Tested different numbers of clusters.
- Checked the elbow method and silhouette scores.

**Problems or things I had to look at:**
- The silhouette scores were quite close, so I need to look at the clusters themselves as well.

**Completed:**
- Ran and saved the cluster graph and comparison table.
- Added a short conclusion explaining what the clusters show.

## GitHub history

### 2 November 2026

- Added the requirements file.
- Added the dataset source link to the README.

### 29 November 2026

- Updated the README and sources file.
- Added this development diary.
- Checked the notebooks and noticed that the EDA notebook still needs to be completed.

### Decision Tree

**Work completed:**
- Added a Decision Tree to predict whether an anime has a score of 7.5 or higher.
- Used genre, type, age rating, episodes and release year as features.
- Made the tree smaller so its rules are easier to read.
- Added a confusion matrix, feature importance chart and tree visualisation.

**Completed:**
- Re-ran the updated notebook with the smaller tree and without the number of ratings as a feature.
- Saved the updated evaluation results and tree visualisation.

## Current work to do

- Run and save the new graph and cluster summary cells in the K-Means notebook.
- Run and save the updated Decision Tree notebook.
- Compare the final Decision Tree results with Logistic Regression.
- Write the final report and check all notebooks run correctly.

## Weekly updates

I will keep adding to this diary at least once a week with what I worked on, any problems and what I plan to do next.
