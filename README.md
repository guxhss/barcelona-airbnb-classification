# Barcelona Airbnb — Listing Success Prediction

Binary classification project using Barcelona Airbnb data to predict 
whether a listing is recommended based on its characteristics.
Work in progress — part one of an ongoing supervised learning project.

## Overview

The dataset contains 18,177 Airbnb listings from Barcelona. A listing 
is classified as recommended (target = 1) if its average review score 
is at or above the third quartile and its number of reviews is at or 
above the median, both calculated exclusively on the training set to 
avoid data leakage.

## Dataset

Source: Inside Airbnb — Barcelona (barc.csv)  
18,177 listings, 85 original features, scraped December 2025.

## Target Variable

Recommended (1): review_scores_rating >= Q3 and number_of_reviews >= Q2  
Not recommended (0): otherwise  
Quartiles computed on training set only.

## Models

- Logistic Regression with standardisation
- K-Nearest Neighbours
- Nearest Centroid

Evaluation: stratified k-fold cross-validation, accuracy, precision, 
recall, F1-score and confusion matrix.

## Features Used

room_type, accommodates, bathrooms, bedrooms, beds, minimum_nights,  
availability_365, calculated_host_listings_count, review_scores_rating,  
review_scores_accuracy, review_scores_cleanliness, review_scores_checkin,  
review_scores_communication, review_scores_location, review_scores_value

## Status

Work in progress. This notebook covers exploratory analysis, 
preprocessing and initial model comparison. Further modelling 
planned for part two.

## Tools

Python, Pandas, Scikit-learn, Seaborn, Matplotlib

## How to Run

pip install pandas numpy scikit-learn seaborn matplotlib  
jupyter notebook projeto.ipynb

## Files

- projeto.ipynb — main analysis notebook
- barc.csv — Barcelona Airbnb dataset