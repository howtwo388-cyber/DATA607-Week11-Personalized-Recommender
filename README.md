# DATA 607 - Assignment 11: Personalized Recommender System

## Project Overview

This project develops a personalized movie recommendation system using R and item-to-item collaborative filtering.

The project extends Assignment 3A: Global Baseline Estimate (GBE) by incorporating movie similarities and individual user preferences to generate personalized recommendations.

The performance of both recommendation methods is evaluated using Mean Absolute Error (MAE) and Root Mean Squared Error (RMSE).

## Dataset

The project uses the original movie ratings dataset from Assignment 3A.

- **File:** `Data/movie_ratings.csv`
- **Observed Ratings:** 61
- **Users:** 16
- **Movies:** 6
- **Rating Scale:** 1 to 5
- **Variables:** critic, movie, rating
- **Missing User-Movie Combinations:** 35

## Research Questions

1. How can movie rating patterns be used to generate personalized recommendations?
2. Which movies should be recommended to users based on their previous ratings?
3. How accurate are the personalized rating predictions?
4. How does the personalized recommender compare with the Global Baseline Estimate?

## Recommendation Methodology

The personalized recommendation system uses item-to-item collaborative filtering.

The algorithm calculates movie similarities using Pearson correlation and generates predictions based on users' previous ratings.

The Global Baseline Estimate is incorporated to support rating predictions when sufficient positive movie similarity information is unavailable.

## Model Evaluation

Both models are evaluated using the same training and testing datasets.

- **Training Ratings:** 50
- **Testing Ratings:** 11
- **Evaluation Metrics:** MAE and RMSE

The project compares the prediction accuracy of the Global Baseline Estimate and the personalized recommendation model.

## Results and Analysis

The recommendation system evaluates 35 missing user-movie combinations and generates personalized movie recommendations for 12 users.

Four users have already rated all six movies and therefore have no additional movies to recommend.

The project also revisits the example from Assignment 3A involving Param.

The Global Baseline Estimate recommends Jungle Book, while the personalized model recommends Pitch Perfect 2.

This comparison demonstrates how collaborative filtering can change recommendations based on individual preferences and movie similarities.

## RPubs Publications

### Approach

[View Assignment 11 Approach](https://rpubs.com/howtwo3/DATA607-Week11-Personalized-Recommender-Approach)

### Code Base

[View Assignment 11 Code Base](https://rpubs.com/howtwo3/DATA607-Week11-CodeBase)

## Project Status

- [x] Approach
- [x] Code Base
- [x] Model Evaluation
- [x] Comparison with Assignment 3A
- [x] Video Presentation

## Video Explainer

**RPubs Video Presentation:**
https://rpubs.com/howtwo3/DATA607-Week11-Video

**YouTube Video:**
https://youtu.be/x7SjLRXnbnw

**Code Base:**
https://rpubs.com/howtwo3/DATA607-Week11-CodeBase

## Tools and Technologies

- R
- RStudio
- Quarto
- tidyverse
- ggplot2
- knitr
- kableExtra
- GitHub
- RPubs

## Author

Patricio Romero

DATA 607 - Fall 2026

CUNY School of Professional Studies
