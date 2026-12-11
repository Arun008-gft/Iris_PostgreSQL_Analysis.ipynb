# Iris Dataset Analysis Using Python and PostgreSQL

## Project Overview
This project analyzes the Iris Flower Dataset using Python, Pandas, PostgreSQL, and Google Colab. The dataset is stored in a PostgreSQL database, and SQL queries are executed using Python to analyze flower measurements and species.

## Objectives
- Collect a small public dataset.
- Load and explore the dataset using Pandas.
- Connect Python with PostgreSQL.
- Store the dataset in a PostgreSQL table.
- Execute three SQL queries using Python.
- Create charts to visualize the results.
- Understand the dataset through simple analysis.

## Dataset Details

**Dataset Name:** Iris Flower Dataset

**Source:** UCI Machine Learning Repository

**Dataset Link:** https://archive.ics.uci.edu/dataset/53/iris

**Total Records:** 150

**Total Columns:** 5

### Column Description

| Column Name | Description |
|---|---|
| sepal_length | Length of the sepal |
| sepal_width | Width of the sepal |
| petal_length | Length of the petal |
| petal_width | Width of the petal |
| species | Type of Iris flower |

### Flower Species
1. Iris-setosa
2. Iris-versicolor
3. Iris-virginica

## Technologies Used
- Python
- Google Colab
- Pandas
- PostgreSQL
- Neon Cloud Database
- SQL
- Matplotlib
- Seaborn
- GitHub

## Project Workflow

1. Select and download the Iris dataset.
2. Load the dataset using Pandas in Google Colab.
3. Display the first five rows using `df.head()`.
4. Check the dataset dimensions using `df.shape`.
5. Connect Python to PostgreSQL.
6. Create a PostgreSQL table.
7. Insert the Iris dataset into the table.
8. Execute three SQL queries using Python.
9. Generate charts with titles and axis labels.
10. Write observations based on the analysis.

## SQL Queries

The project uses three SQL queries:

1. Display the total number of flower records.
2. Calculate the average petal length for each species.
3. Find the average sepal length and sepal width for each species.

## Data Visualization

The project includes charts to understand:
- Average petal length by flower species.
- Comparison of sepal length among different flower species.

## Key Findings

The Iris dataset contains 150 flower records belonging to three species. The three species have different flower measurements. Petal measurements are useful for understanding the differences between species. SQL queries help summarize the dataset, while charts make the results easier to understand.

## Repository Structure

```text
Iris-PostgreSQL-Analysis/
│
├── Iris_PostgreSQL_Analysis.ipynb
├── README.md
└── iris.csv
```

## How to Run the Project

1. Open the Google Colab notebook.
2. Run the Python cells one by one.
3. Configure your Neon PostgreSQL connection securely.
4. Load the dataset into PostgreSQL.
5. Execute the SQL queries.
6. View the generated charts and observations.

## Conclusion

This project demonstrates how Python and PostgreSQL can work together for data analysis. Pandas is used for data loading and preprocessing, PostgreSQL is used for storing and querying data, and Matplotlib is used for data visualization.

## Author

Created as a Data Analysis Project using Python and PostgreSQL.
