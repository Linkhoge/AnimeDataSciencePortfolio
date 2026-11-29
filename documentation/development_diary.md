# Development Diary

This file is a short record of the work on the anime data project. The dates for some of the earlier work were not saved, so I have grouped those notes by task instead.

## Data preparation

I loaded the Kaggle dataset and checked the columns, missing values and duplicate anime IDs. I removed duplicate IDs and cleaned some columns so the data could be used in the other notebooks.

Some columns had a lot of missing values. I also had to change a few values into numbers and dates.

## Exploratory analysis

I made charts to get a better idea of what is in the dataset. I looked at anime scores, genres, types, release years, episode counts and the number of ratings.

This helped me see what information was available before trying the models.

## Linear regression

I checked whether anime with more ratings tend to have higher scores. The number of ratings has a very wide range, so I used a log transformation.

I also compared the model with a simple baseline. The model does not explain every difference in anime scores, so its predictions have limits.

## Logistic regression

I tested whether anime details could help predict if a score is 7.5 or higher. I tried different groups of features and checked the results using precision, recall, F1 and ROC AUC.

The two score groups are not the same size. This means accuracy on its own does not tell the whole story. I also made sure the score itself was not used as an input to the model.

## K-Means

I used score, number of ratings, episode count and release year to group similar anime. I scaled the features because they use different number ranges.

I tested a few cluster numbers and looked at the elbow graph and silhouette scores. The scores were quite close, so the groups also need to be checked using the charts and summary table.

## Decision Tree

I made a small decision tree to predict whether an anime score is 7.5 or higher. I left out the number of ratings so the model would focus on details such as genre, type, age rating, episodes and release year.

I kept the tree shallow so its rules would be easier to read. The results also show that the model misses some anime that are actually in the high-score group.

## Still to do

- Check the results from all the notebooks.
- Finish the final conclusions.
- Complete and check the project report.
