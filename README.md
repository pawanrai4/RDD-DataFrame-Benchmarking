# RDD-DataFrame-Benchmarking
RDD and DataFrame Transformation Benchmarking using Apache Spark 4.0.5.
# RDD and DataFrame Transformation Benchmarking

## 1. Project Overview
This project is part of M.Tech (Computer Science and Engineering – Big Data Analytics), Unit 3, Activity 2.

The objective is to compare Apache Spark RDD and DataFrame transformations and study their performance, caching, partitioning and execution behaviour.

## 2. Dataset
- Dataset: Online Retail Dataset
- Source: UCI Machine Learning Repository
- Original Records: 541,909
- Cleaned Records: 397,884
- Data Format: Excel

## 3. Technologies Used
- Python
- Apache Spark 4.0.5
- PySpark
- Google Colab
- Pandas
- Matplotlib

## 4. Implementation
The project includes:
- Loading and cleaning the dataset
- RDD transformations: map, filter, reduceByKey and join
- DataFrame transformations: filter, groupBy, aggregation and join
- Comparison of RDD and DataFrame execution time
- Caching and persistence
- Partitioning performance comparison
- Spark SQL query execution and explain plan
- Spark UI monitoring through REST API

## 5. Performance Results

| Parameter | Result |
|---|---:|
| Average RDD Execution Time | 9.8792 seconds |
| Average DataFrame Execution Time | 1.0287 seconds |
| DataFrame Speed Advantage | Approximately 9.6 times |
| Best Partition Count in Test | 4 |
| Failed Spark Tasks | 0 |

*Note: Performance values are specific to this Google Colab execution environment.*

## 6. Spark UI Monitoring

- Total Stage Records: 106
- Completed Stages: 55
- Skipped Stages: 51
- Failed Tasks: 0
- Shuffle Read: 300,188 bytes
- Shuffle Write: 296,929 bytes
- Stored RDD Entries: 3

Spark UI metrics were collected through the Spark UI REST API.

## 7. Repository Files

- `RDD_DataFrame_Benchmarking.ipynb` – Complete implementation notebook
- `FinalReportF.pdf` – Activity 2 final report
- `Activity2_Supporting_Files.zip` – Performance graphs, CSV files, observations and exported results
- `README.md` – Project documentation

## 8. How to Run
1. Open the Jupyter Notebook using Google Colab.
2. Run the notebook cells in sequence.
3. Install the required PySpark package when prompted.
4. Execute the transformations and performance experiments.
5. Review the generated graphs, CSV outputs and Spark UI observations.

## 9. Conclusion
The experiment showed that DataFrame transformations performed faster than RDD transformations for the tested workload. Partitioning and caching experiments demonstrated the importance of performance tuning in Apache Spark.
