## Why Data Visualisation Matters

In the age of big data, making sense of complex datasets is a key skill, and that’s where visualisation comes in. Graphical representations of data help us communicate findings clearly and reveal patterns and outliers that might be missed in tabular views. For data mining, trend detection, and generating insight, using the right type of visualisation can make all the difference.

This wiki shows how different graph types can be used to aggregate and analyse large-scale public safety data. While the dataset used here is crime in New Zealand, the methods apply broadly to a range of analyses. I used open-source data from New Zealand Police’s Victimisations Demographics dataset. The visualisations were created using R - The full code is available in this [R Notebook](https://github.com/ivinnyaraujo/dataengineer-datascience-python/wiki/_new#).

## Tools & Libraries
The data covers over X cases between 2017 and 2024. To process and analyse it, we used R Studio with the following key libraries:

* ggplot2 – for creating a range of graphics
* readr – for efficient and fast data import
* e1071 – to calculate skewness, helping us understand the shape of distributions
* moments – to calculate additional statistical moments like kurtosis

## Visualising Aggregated Annual Trends
### Bar Chart: Total Victimisation by Year
The first chart is a bar plot showing the number of victimisation cases per year. This is a simple but effective way to spot macro-level trends. Bar charts make it easy to compare totals across categories (in this case, years). Peaks in 2022 and 2024 stand out clearly, indicating possible external factors driving higher crime.

![image](https://github.com/user-attachments/assets/e62457f5-ad2b-441b-9b36-e3ca4cf03ed7)
> Insight: 2022 recorded the highest number of cases, which may reflect the socio-economic conditions post-COVID-19.
