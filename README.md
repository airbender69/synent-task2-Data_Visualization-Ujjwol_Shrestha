Problem Statement
The objective of this task is to use data visualization techniques to explore the Iris dataset. By creating various plots, we aim to identify patterns, correlations, and distributions that distinguish the three species of Iris flowers.

Dataset Details
- **Source:** [Kaggle - Iris Species](https://www.kaggle.com/datasets/uciml/iris)
- **Features:** Sepal Length, Sepal Width, Petal Length, Petal Width.
- **Target:** Species (Setosa, Versicolor, Virginica).

Approach
I used **Pandas** for data management and **Seaborn/Matplotlib** for the following visualizations:
1. **Univariate Analysis:** **Histograms** with KDE to view the spread and frequency of individual measurements.
2. **Bivariate Analysis:** **Scatter Plots** to observe species clustering and feature relationships.
3. **Multivariate Analysis:** **Pairplots** to visualize all feature combinations simultaneously.
4. **Aggregate Analysis:** **Bar Charts** to compare the average petal width across the three species.

Key Insights
- **Clear Separation:** Iris-Setosa is the most distinct species, showing significantly smaller petals compared to others.
- **Strong Correlation:** Petal length and petal width are highly correlated, making them the best indicators for species classification.
- **Data Distribution:** Most features follow a near-normal distribution, though petal measurements show a distinct "gap" between Setosa and other species.
