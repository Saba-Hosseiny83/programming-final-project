# Tehran Housing Market Analysis

## Project Overview

This project explores Tehran's housing market using Python,
exploratory data analysis (EDA), statistical methods,
and data visualization.
This project was originally developed in 2023 as the final project for my university programming course. In 2026, I revisited and refined it with the assistance of Julius AI to improve the analytical workflow, statistical methodology, code organization, and documentation before publishing it on GitHub as part of my data analysis portfolio.

The main objective is to investigate housing price distributions
and the relationship between property characteristics and prices.

## Dataset

The dataset contains information about residential properties,
including:

- Property area
- Number of rooms
- Location
- Parking
- Warehouse
- Elevator
- Property price

## Data Quality Assessment

- Missing value detection
- Duplicate record identification
- Data type conversion
- Area format correction
- Outlier detection using IQR and Log MAD
- Price consistency checks

## Exploratory Data Analysis

- Descriptive statistics
- Housing price distribution
- Logarithmic transformations
- Price per square meter analysis
- Relationship between property size and price

## Statistical Analysis

- Pearson correlation
- Spearman correlation
- Linear regression
- Quadratic regression


## Analysis and Visualizations

### Housing Price Distribution

![Price Distribution](figures/02_price_distribution.png)

### Relationship Between Area and Price

![Size and Price](figures/03_size_price.png)

### Housing Prices by Location

![Location Medians](figures/04_location_medians.png)

### Correlation Analysis

![Correlations](figures/06_correlations.png)


## Key Findings

- Housing prices exhibit a right-skewed distribution.
- Larger properties generally tend to have higher prices.
- The Pearson correlation between area and price is 0.548.
- The Spearman correlation between area and price is 0.706.
- Logarithmic transformations improve the visualization
  of price distributions.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Google Colab

## Project Background

This project was originally developed three months ago
as the final project for my university programming course
and is now being published on GitHub as part of my
data analysis portfolio.
