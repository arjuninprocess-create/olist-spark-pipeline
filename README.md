# olist-spark-pipeline
olist is an online shop which keeps track of thinks like:

* orders
* payment
* product
* customer
* review
  etc.
When the score for the review and delivery dates data sits in different files it's to tell if the late deliveries are making the customers unhappy. Therefore, we make pipelines to connect them. Spark does this work in parallel because it is a big data. 

# Ingestion [Notebook 1]

The first think to be done is to insert the data or in this case the csv files to the spark. after that we check if the data is having any missing values, any rows or column missing. 

Problem : the review comment containing line breaks was splitting into fake rows.

Fix: to fix that Multiline option was used. 

# Cleaning and Integration [Notebook 2]

Cleaning: fixed misspelled column names, gave products with no category the value "unknown", removed 2 broken products, and checked for duplicates and impossible dates. 

Aggregating: some orders had 2 payments or 2 reviews. You squashed them to one row per order so nothing would be double-counted.

Integration: joined 7 tables into one big table, sales (112,650 rows, one per item sold). The row count matched, which proves the joins didn't duplicate anything. 

New columns: delivery days, late yes/no, year, month.

Save: wrote it as Parquet, a compressed, column-based format, split into folders by year and month. That's the Load in ETL.

# Analytics [Notebook 3]

5 sql queries is written on a clean table. 

* Revenue over time.
* Top categories
* late vs reviews
* Late percentage of states
* payment type

# Dataset
Brazilian E-Commerce Public Dataset by Olist
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce.

# How to run 
upload the 9 CSVs to /Volumes/workspace/default/olist/, then run the 3 notebooks in order.

# Key findings

late orders 2.57 stars vs 4.29 stars on time; the November 2017 peak; AL at 23.9% late, RJ at 13.5% late).

# Charts
"see the charts/ folder".

# Tools
Apache Spark (PySpark, Spark SQL), Databricks Free Edition, Parquet
