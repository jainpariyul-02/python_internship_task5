Answer of interview questions:

1. What is Pandas used for?
->Pandas is a Python library used primarily for data manipulation and analysis. It provides data structures like DataFrames for easy cleaning, transforming, and analyzing structured data.

2. What's a DataFrame?
->A DataFrame is the main Pandas data structure. It is a two-dimensional, labeled table, similar to a spreadsheet or SQL table, with columns of potentially different types.

3. How do you read a CSV file?
->You use the Pandas function pd.read_csv('filename.csv').

4. What is groupby()?
->groupby() is a method used to split the DataFrame into groups based on some criterion (e.g., common values in a column) and then apply an aggregation function (like sum(), mean()) to each group.

5. How do you filter rows?
->Rows are filtered by using boolean indexing (or masking). 

6. Difference between loc[] and iloc[]?
->loc[] is primarily label-based (using column names and index labels). iloc[] is primarily integer-position-based 

.7. What does .head() do?
->head() is a method that returns the first 5 rows of a DataFrame or Series, useful for quickly inspecting the data structure and content.

8. How can you create a bar chart?
->You can create a bar chart by calling the .plot(kind='bar') method on a Pandas Series or DataFrame. This uses the Matplotlib library internally.

9. What's the shape of a DataFrame?
->The shape of a DataFrame refers to the dimensions of the table, returned as a tuple showing (number of rows, number of columns).

10. What is NaN?
->NaN stands for ""Not a Number"". In Pandas, it is the standard marker used to represent missing or undefined values in the data.