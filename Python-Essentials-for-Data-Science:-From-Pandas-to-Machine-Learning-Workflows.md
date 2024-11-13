Python is a versatile, open-source programming language that has become one of the most popular choices in software development. Its simplicity, readability, and extensive ecosystem of libraries and frameworks make it suitable for a wide range of applications. Python is widely used across diverse domains, including web development, task automation, data analysis, and machine learning, thanks to its adaptability and powerful functionality.

### What is a Variable in Python?

A **variable** in Python is a name that holds a value. The value can change during the program’s execution.

**Key Points:**
- **Dynamic Typing**: don’t need to specify a type for a variable. Python automatically determines the type based on the assigned value.
- **Reassigning Values**: the value of a variable can change at any time.

**Example:**

```python
# Assigning a value to a variable
x = 10       # 'x' holds an integer
print(x)     # Output: 10

# Reassigning the value
x = "Hello"  # Now 'x' holds a string
print(x)     # Output: Hello
```

**Variable Naming:**
* Must start with a letter or underscore.
* Can contain letters, numbers, and underscores.
* Case-sensitive (x and X are different).

Example:
```python
my_var = 100   # Valid
_myVar = 200   # Valid
2var = 300     # Invalid, cannot start with a number
```

## Lists

In Python, a list is a built-in data type that holds an ordered collection of items, which can be of any type (e.g., integers, strings, other lists). Lists are mutable, meaning you can modify them after creation (add, remove, or change elements).

### Key Properties:
* Ordered: Items have a defined order, and that order will not change unless you explicitly modify the list.
* Mutable: You can change the list's contents (add, remove, modify elements).
* Indexable: You can access elements using an index (zero-based).

1. Creating a list
Example:

```python
my_list = [1, 2, 3, 'apple', [4, 5]]

# Note that each value in the list my_list has different data types
```

The elements are stored in a sequence; you access them by their index (position) in the list. Lists can store items of any data type (numbers, strings, other lists, etc.).

Exercise:

1. Assign a list with string entries import pandas and pd.read_csv() to the variable commands
```python
commands = ['import pandas','pd.read_csv()']
commands
```

2. Modify the import pandas entry to read import pandas as pd
```python
commands[0] = 'import pandas as pd'
commands
```

3. Add an entry dataframe.head() to the end of the commands list
```python
commands.append('dataframe.head()')
commands
```

4. Assign the length of the commands list to the variable number_of_commands
```python
number_of_commands = len(commands)
number_of_commands
```

## Dictionary
When working with collections of data in Python, lists and dictionaries are two commonly used data structures, each with its strengths. However, as the dataset grows, you may encounter challenges with list indexing. This is where dictionaries with key-value pairs can offer significant advantages. While lists offer fast access via indexes, searching for a specific item by value (instead of index) can be slow, requiring you to scan the entire list.

Dictionaries store data as key-value pairs. The key is a unique identifier, which makes it easy to access and manage specific data without worrying about the position of each item. Accessing a value is done through its key, making lookups fast and intuitive, even for large datasets. There’s no need to remember or calculate an index.

```python
# List (inefficient for large datasets)
employee_list = ['Alice', 'Bob', 'Charlie', 'David']

# Dictionary (efficient and readable)
employee_dict = {
    101: 'Alice',
    102: 'Bob',
    103: 'Charlie',
    104: 'David'
}

# Accessing employees by their unique ID (fast and easy)
print(employee_dict[103])  # Output: Charlie

```

## Methods

In Python, a method is simply a function that is attached to an object (such as a list, string, or custom object you create). You can think of a method as a special function that allows you to do something with the data inside an object.

**Think of a method like an action you can perform on an object. For example:**

* You have a remote control (the object).
* You can press buttons on the remote (the methods) to perform actions, like turning on the TV or changing the channel.

Methods help organise code by grouping related actions inside classes. They make code more readable and modular and allow to reuse of functionality easily. In short, methods are a way to tell objects what to do. Whether it's a dog barking, a car tracking how many have been created, or a calculator performing an addition — methods allow encapsulating behavior and manipulating data inside objects in an easy-to-understand way. Using a method is typically called calling the method or applying the method.

Methods perform a task and return an output. For example, .head() finds the top five rows of a DataFrame and outputs them. Because methods perform tasks, they come with parentheses () that let input parameters control how the task is done.

Each variable type in Python comes with built-in tools called methods, such as:

* head() for displaying the first five lines of a DataFrame
* append() for adding new elements to a list

We can modify the method to display a different number of rows using the built-in parameter **_n_** (for the number of rows). We would say we have _**called**_ the **_.head()_** method and _**passed**_ the **_argument 10_** to the parameter.

```python
DataFrame.head(n=10)

# All methods with keyword parameters follow the same structure
variable.method(keyword=argument)
```

If a method only has one parameter, it isn’t strictly necessary to state the parameter name. For example, the .head() method only has the parameter n.

```python
DataFrame.head(10)

#Instead of:
DataFrame.head(n=10)
```

While this makes the code shorter, it is always good practice to specify the parameter keywords wherever possible to make the code easier to understand.

## Attributes
Attributes in Python are variables that store information related to an object or class. For example, in the context of a pandas DataFrame, the attribute _dtypes_ contains the data types of the DataFrame's columns. Unlike methods, attributes are not functions; they do not require parameters or arguments to be passed. They are typically used to hold data associated with an object and can be accessed directly. Attributes are static in nature, meaning their value is not computed on-the-fly or dynamically like a method; rather, they represent predefined data stored within the object or class.



# Pandas
The Pandas library is one of the most essential and widely used tools in data science, data analysis, and machine learning. It provides powerful, flexible data structures, particularly the DataFrame, which simplifies data cleaning, exploration, analysis, and preparation for machine learning of structured data, whether working with tables, CSVs, Excel files, or SQL databases.

## Data Types

Pandas provides a variety of data types to accommodate different kinds of data. Choosing the right data type ensures memory efficiency, better performance, and cleaner code, especially when working with large datasets. The most commonly used types in Pandas are numeric (int64, float64), strings (object), boolean (bool), and date/time (datetime64).

In pandas, datasets are represented as DataFrames, which are tables containing both numbers and text. The DataFrame is a special variable type in pandas used to store and manage structured data.

| **Data Type**       | **Description**                                                                                                                                           | **Example**                          |
|---------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------|
| **Numeric Types**    |                                                                                                                                                           |                                      |
| `int64`             | Integer values                                                                                                                                           | 1, 100, -23                          |
| `float64`           | Floating-point values                                                                                                                                     | 3.14, -0.99, 1.234e5                 |
| `complex128`        | Complex numbers                                                                                                                                           | 3 + 4j                               |
| **String/Object Types** |                                                                                                                                                       |                                      |
| `object`            | General data type for text or mixed data types (e.g., strings, lists).                                                                                   | 'Alice', [1, 2, 3]                   |
| `string`            | Efficient type specifically for string data, introduced in Pandas 1.0.                                                                                  | 'Hello', 'World'                     |
| **Boolean Type**     |                                                                                                                                                           |                                      |
| `bool`              | Represents binary values, typically `True` or `False`. Often used for logical operations or flags.                                                      | `True`, `False`                      |
| **Datetime Types**   |                                                                                                                                                           |                                      |
| `datetime64`        | Represents date and time values.                                                                                                                          | 2023-10-10 14:30:00                  |
| `timedelta64`       | Represents the difference between two dates or times.                                                                                                   | 5 days, 2 hours                      |
| **Categorical Type** |                                                                                                                                                           |                                      |
| `category`          | Used for columns with a limited number of unique values, such as categorical labels. More memory-efficient for repetitive string values.                   | 'Male', 'Female', 'Red', 'Green'     |
| **Nullable Types**   |                                                                                                                                                           |                                      |
| `Int64`, `Float64`, `boolean` | Nullable types that allow missing values (NaN for numeric types, `None` or `NaN` for boolean).                                                        | `NaN`, `None`, `True`                |
| **Sparse Data Types**|                                                                                                                                                           |                                      |
| `Sparse[float64]`   | Used for large datasets with mostly missing (sparse) data, storing only non-null values to be memory efficient.                                             | Sparse data with `NaN` values         |
| **Period Type**      | Represents periods of time (e.g., yearly, monthly, or quarterly). Useful for time spans instead of specific timestamps.                                   | '2023-Q1', '2023-05', '2023-10'       |

### Check Data Types
Different columns of a dataset can contain different data types. The type of each column indicates what kinds of analyses can be performed, such as calculating total counts or averages.

```python

import pandas as pd
url = 'https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data/csse_covid_19_daily_reports/12-31-2020.csv'
covid_data = pd.read_csv(url)

# Checking data types
covid_data.dtypes
```
### Assign Data Types
Pandas assign a data type to each column, however, these assignments aren’t always correct. To assign data types to a variable:

```python
# Assign the type of "dozen" to the variable dozen_type. The output must be a string.
dozen_type = type(dozen)

# show output
dozen_type
```

## Data Import and Export

```python
# Import Pandas Library
import pandas as pd

# URL of the open dataset
url = 'https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data/csse_covid_19_daily_reports/12-31-2020.csv'

# Reading the CSV data from the URL - pd.read_csv(url): This function reads the CSV data directly from the URL into a Pandas DataFrame.
covid_data = pd.read_csv(url)

# Display the first 5 rows of the dataset
# It is always a good idea to preview a dataset immediately after importing it
print(covid_data.head())
```


# Advantages of Using Delta Tables Over CSV for Machine Learning Models

* **Better Performance**: Delta tables are optimised for fast reads and writes, which makes them more efficient for handling large datasets compared to CSV files that can be slow and memory-heavy.
* **Scalability**: Delta tables are designed to handle large-scale data and can easily scale with distributed systems like Apache Spark, making them a better choice for big data workloads.
* **Data Integrity**: Delta tables support ACID transactions, ensuring that data is consistent and reliable, unlike CSV files which can become corrupted when modified by multiple users at once.
* **Schema Flexibility**: Delta tables allow schema evolution, meaning you can safely add or change columns without breaking your workflow. In contrast, updating a CSV file can be cumbersome and error-prone.
* **Version Control**: Delta supports time travel, so you can easily access previous versions of your data. This is not possible with CSV files, which lack versioning capabilities.
* **Data Quality**: Delta tables support data validation and automatic deduplication during writes, reducing the need for manual data cleaning that often comes with working with CSV files.

In short, Delta tables provide improved performance, better scalability, and greater data integrity than CSV files, making them a more practical and robust choice for machine learning projects.
