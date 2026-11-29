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

