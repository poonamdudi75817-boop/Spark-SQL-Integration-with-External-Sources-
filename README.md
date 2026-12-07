# Activity 3: Spark SQL Integration with External Sources

## Introduction

In this activity, I used Apache Spark and PySpark to work with an external dataset. The main purpose was to load data into Spark, perform SQL queries, improve query performance, and save the final result in Parquet format. I used the Adult Income Dataset from the UCI Machine Learning Repository.

## Dataset Preparation

I used the Adult Income Dataset. It contains information about people, such as age, education, workclass, occupation, working hours, and income.

**Dataset Link:** https://archive.ics.uci.edu/dataset/2/adult

**Direct CSV Link:** https://archive.ics.uci.edu/ml/machine-learning-databases/adult/adult.data

First, I downloaded the CSV file and loaded it into a Spark DataFrame. I defined the schema and checked the column names and data types. I also prepared the data by trimming extra spaces, converting '?' values into null values, removing duplicate records, and removing rows with missing values in important columns.

## Tools and Technologies Used

- Python
- Apache Spark
- PySpark
- Spark SQL
- Google Colab
- Parquet
- GitHub

## SQL Query Implementation

After loading the dataset, I created a temporary SQL view and performed different queries using Spark SQL.

The following operations were performed:

- **Join:** Combined the adult records with occupation summary information.
- **Aggregation:** Calculated the number of people and average working hours for each occupation.
- **Window Function:** Used `ROW_NUMBER()` to rank records according to working hours within each education group.
- **CTE:** Used a Common Table Expression to calculate average weekly working hours for each education group.
- **Subquery:** Found occupations with average working hours higher than the overall average.

These queries helped me understand how Spark SQL can be used for data analysis.

## Query Optimization and Performance Tuning

I applied optimization techniques to improve query execution.

- Enabled Adaptive Query Execution.
- Used a broadcast join for the smaller occupation summary table.
- Set the Spark SQL shuffle partitions.
- Checked the query execution plan using the `EXPLAIN` command.
- Compared the execution time of a normal join and a broadcast join.

I recorded the actual execution times from the notebook. The performance result can be different depending on the system and available resources.

## Output Generation and Storage

After completing the queries and optimization, I saved the processed data in Parquet format. I used Snappy compression and partitioned the output by education.

I then read the saved Parquet data again and checked its row count. This helped me confirm that the output was saved and could be read successfully.

## Log File and Performance Record

I created a log file to record important execution details, including:

- Spark version and application ID.
- Data loading and cleaning information.
- SQL query execution steps.
- Normal join and broadcast join execution times.
- Parquet output information.

The log file helps keep a record of the work performed and can help identify errors during execution.

## How to Run the Project

1. Download the notebook from this repository.
2. Open Google Colab.
3. Upload the notebook.
4. Run the cells from top to bottom.
5. Check the SQL query results and query execution plans.
6. Record the actual execution times.
7. Generate and download the log file.
8. Download the Parquet output ZIP file.

## Project Files

- `Activity3_Spark_SQL_Integration.ipynb` – Complete PySpark notebook.
- `Activity3_Spark_Execution.log` – Spark activity execution log.
- Parquet output ZIP – Processed data saved in Parquet format.
- `README.md` – Project description and instructions.
- Screenshots – Important code outputs and performance results.

Upload the notebook, log file, Parquet output, and screenshots after generating them by running the notebook.

## Conclusion

In this activity, I learned how to connect Spark with an external CSV dataset and load it into a Spark DataFrame. I practised SQL joins, aggregations, window functions, CTEs, and subqueries. I also learned how to use broadcast joins and query execution plans for performance tuning. Finally, I saved the processed data in Parquet format and created a log file to record the execution details. This activity helped me understand how Spark SQL is used for data processing and analysis.

## References

- UCI Machine Learning Repository – Adult Dataset: https://archive.ics.uci.edu/dataset/2/adult
- Apache Spark Documentation: https://spark.apache.org/docs/latest/
- PySpark Documentation: https://spark.apache.org/docs/latest/api/python/

