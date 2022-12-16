
This started as an exercise on logistic regression and decision trees.

After working on this notebook I started working on the Richter's Predictor competition hosted by Driven Data.

This is a [link to the starter notebook on Colab.](https://github.com/mongrelDS/Richters-Predicter/blob/main/Logistic_Regression_and_Decision_Trees_with_Nepal_Data.ipynb)

Spoiler: I am at [rank 199 as of 2022 - 12 -15](https://www.drivendata.org/competitions/57/nepal-earthquake/leaderboard/?page=4) 

![Score as of 2022 12 15](https://github.com/mongrelDS/Richters-Predicter/blob/main/shot_221215_122137.png?raw=true)

* scored 0.7482 (Rank 211 ) on driven data as of 2022 12 15
* scored 0.7447 (Rank 400) on driven data as of 2022 12 14
* scored 0.5653 (Rank 1500) on driven data as of 2022 12 05

# The Data Set

To gather the data, surveys were conducted by Kathmandu Living Labs and the Central Bureau of Statistics, both of which are a part of the National Planning Commission Secretariat of Nepal. This study is one of the most complete data compilations following a disaster ever carried out. Important details about household conditions, the effects of earthquakes, and socioeconomic and demographic data are provided.

## Machine learning is a force for good in the world.

Let me give a brief background regarding this event before I write about the data model.

## Real-world Background : Nepal Earthquake

On April 25, 2015, Nepal was struck by the 7.6-magnitude Gorkha earthquake. The epicenter was located about 76 kilometers (km) northwest of Kathmandu, the capital. It was followed by more than 300 aftershocks. A total of about 9,000 individuals were killed, with 55% of the victims being female, and over 100,000 others were injured. A third of Nepal's population, or eight million people, have been impacted.

## The Challenge : Predict Earthquake Damage

The Data set includes descriptive information about the buildings before and after the earthquake. This presents us with a unique natural experiment to study the factors that contribute to severe damage in buildings.