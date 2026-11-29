# Development Diary

This is my development diary for the anime data science project. I will use it to keep track of what has been done, any problems and what I need to do next.

## Earlier project work

The notebooks below are already in the repository. The exact dates when I worked on each one are not shown by the commit history, so I have not assigned made-up dates to them.

### Data preparation

**Work completed:**
- Loaded the original anime CSV file and checked the number of rows and columns.
- Checked the data types, missing values and duplicate records.
- Removed repeated anime IDs and cleaned up the text columns.
- Converted the main numeric columns and the airing dates.
- Created a release year column and saved a cleaned copy of the dataset.

**Problems or things I had to look at:**
- Some columns had missing values, so I did not remove every row with missing data. Different notebooks use different columns.
- Some numeric values needed to be converted before they could be used.

**Next steps:**
- Check the cleaned dataset again before using it in the final notebooks.

### Linear regression

**Work completed:**
- Investigated whether anime with more ratings generally have higher scores.
- Used the number of ratings as the input and the anime score as the target.
- Applied a log transformation to the number of ratings.
- Split the data into training and testing sets.
- Compared linear regression against a mean baseline.
- Checked the predictions, residuals, MAE, RMSE and R-squared.

**Problems or things I had to look at:**
- The data had a wide range of rating counts, so the log transformation made the values easier to work with.
- The model showed a relationship, but it did not explain all the differences in anime scores.

**Next steps:**
- Make sure the conclusion explains what the results mean and why the model is limited.

### Logistic regression

**Work completed:**
- Set up a classification question to identify anime with a score of 7.5 or higher.
- Used popularity, release year, episode count, type, genre and age rating as features.
- Compared numeric features, categorical features and the combined features.
- Added a baseline and evaluated the results using precision, recall, F1 and ROC AUC.
- Checked the confusion matrix, ROC curve and precision-recall curve.
- Tested different score cut-offs and used five-fold cross-validation.

**Problems or things I had to look at:**
- The high-rated and other anime groups are not the same size, so accuracy on its own is not enough.
- I had to make sure the anime score was not used as an input feature because it is what creates the target.

**Next steps:**
- Explain the precision and recall results properly.
- Make the limitations clearer, especially that the number of ratings might not be known for a new anime.

### K-Means clustering

**Work completed:**
- Selected score, rating count, episode count and release year for clustering.
- Applied log transformations to rating count and episode count.
- Scaled the features before using K-Means.
- Tested between two and seven clusters.
- Compared the elbow results and silhouette scores.
- Started using PCA to visualise the clusters.

**Problems or things I had to look at:**
- Rating counts and episode counts have large ranges, so they needed to be transformed.
- The silhouette scores were fairly close, so I need to look at the actual cluster results as well.

**Next steps:**
- Finish the PCA visualisation.
- Compare the average features and sizes of each cluster.
- Add a proper explanation of what the clusters show.

## GitHub history

### 2 November 2026

- Added the requirements file.
- Updated the README with the source link for the anime dataset.

### 29 November 2026

- Reviewed the repository and its current structure.
- Updated the README so it explains the project and how to navigate the notebooks.
- Added more sources used for the dataset and Python libraries.
- Added this development diary.
- Noticed that the exploratory analysis notebook is empty and needs to be completed.

## Current work to do

- Complete the exploratory data analysis notebook.
- Finish the K-Means notebook and explain the clusters.
- Add a Decision Tree classifier and compare it with Logistic Regression.
- Improve the conclusions in the notebooks.
- Finish the final project report.
- Run the notebooks from a fresh kernel and check that the code still works.

## Weekly updates

I need to keep adding to this diary at least once a week. For each new entry I will include the dates, what I worked on, any problems and what I plan to do next.
