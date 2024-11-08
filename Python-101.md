
# Pandas
The Pandas library is one of the most widely used tools in data science, data analysis, and machine learning. It offers powerful and flexible data structures (especially DataFrames) that make handling, manipulating, and analysing data easier.

## Data Import and Export




```python
# Import Pandas Library
import pandas as pd

# URL of the open dataset
url = 'https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data/csse_covid_19_daily_reports/12-31-2020.csv'

# Reading the CSV data from the URL - pd.read_csv(url): This function reads the CSV data directly from the URL into a Pandas DataFrame.
covid_data = pd.read_csv(url)

# Display the first 5 rows of the dataset
print(covid_data.head())
```






* Filtering rows and columns: You can slice, index, and filter your data based on conditions or column values.
* Data transformation: It allows you to apply functions to entire columns or rows to transform or clean data.
* Merging/Joining: Pandas provides simple syntax for merging, joining, and concatenating data from multiple sources (like SQL tables, CSV files, etc.).
* Group operations: You can easily group data (similar to SQL's GROUP BY) and perform aggregate functions like sum, mean, count, etc.