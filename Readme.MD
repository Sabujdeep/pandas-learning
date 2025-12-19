# About Pandas

Pandas is a Python library used for working with data—especially data in tables, like Excel sheets or CSV files.
It’s one of the most important tools in data analysis, data science, and machine learning.

df.head()     # first 5 rows
df.tail()     # last 5 rows
df.info()     # structure of data
df.shape     # rows, columns


df["Name"]                 # one column
df[["Name", "City"]]       # multiple columns
df.loc[0]                  # row by label
df.iloc[0]                 # row by index


df.isnull()                # find missing values
df.dropna()                # remove missing rows
df.fillna(0)               # fill missing values


# Filter
df[df["Age"] > 25]


Where Pandas Fits

Built on top of NumPy
Used together with:
NumPy → math & arrays
Matplotlib / Seaborn → charts
Scikit-learn → machine learning


Pandas = data handling powerhouse
Main objects: DataFrame, Series
Makes data loading, cleaning, and analysis easy