# Spark Complete (Learning / Practice Notebook)

This repository is **not a real or production project**. It is just my personal learning notebook where I practiced Apache Spark (PySpark) basics step by step.

The goal of this notebook was to understand how Spark works by trying out small examples, not to build a meaningful application.

## What’s inside

Everything is in a single Jupyter notebook: `Spark_complete.ipynb`.

It contains small practice exercises like:

- **Basic pandas/parquet practice** – creating a small dataset, checking unique values, saving to Parquet, and comparing file sizes.
- **Practical: Basic Spark application (PySpark)** – creating a `SparkSession`, building a small DataFrame, and using actions like `show()`, `printSchema()`, `count()`, and `describe()`.
- **Transformations vs actions** – trying simple transformations (like `select`/filters) and seeing how actions trigger execution.
- **Understanding Spark execution** – using `explain()` on a grouped aggregation to see Spark’s execution plan.
- **Practical 03: Data cleaning and transformation** – selecting columns, filtering rows, renaming columns, creating new columns, handling missing values (`fillna`), removing duplicates, and sorting.
- **Practical 04: Sales analysis using joins and aggregations** – creating `customers` and `orders` DataFrames, practicing joins (inner/left/right/full outer/left anti), and doing aggregations (`sum`, `count`, `avg`, etc.) for simple business-style questions (total sales per customer/product, revenue, etc.).
- **Practical 05: Window functions** – using window specs with functions like ranking over amounts and partitioned calculations.
- **Practical 07: End-to-end ETL (mini practice)** – writing raw CSVs, reading them back, cleaning data, joining datasets, aggregating into a “gold” dataset, and writing output as Parquet (a simple raw -> clean -> gold flow).

> Note: The numbering/sections are based on how I practiced; it’s a learning notebook, so it may be a bit rough or incomplete in places.

## How Spark works (simple notes)

These are the basic ideas I was learning while doing this notebook:

- **SparkSession**: The entry point to use PySpark. You create a Spark session, then use it to read data and create DataFrames.
- **DataFrame**: A distributed table-like structure (rows and columns). You write transformations on it.
- **Transformations vs Actions**:
  - *Transformations* (e.g., `select`, `filter`, `groupBy`, `join`) define *what* to do. They are **lazy**, meaning Spark doesn’t run them immediately.
  - *Actions* (e.g., `show`, `count`, `collect`, `write`) trigger execution. When an action is called, Spark actually runs the work.
- **Lazy evaluation & DAG**: Spark builds a plan (a DAG – directed acyclic graph) of transformations and optimizes it. It only executes when an action is needed.
- **Execution (high level)**: A Spark app has a **driver** (the main program) that coordinates work, and **executors** that run tasks on data partitions in parallel. For these small local examples, it runs on my machine, but the same concepts apply on a cluster.
- **Why it’s useful**: Spark can process large datasets in parallel and provides a simple API for transformations, SQL-like operations, joins, aggregations, and ETL pipelines.

## How to run

1. Install Python (3.x).
2. Install Jupyter and PySpark:
   ```bash
   pip install jupyter pyspark pyarrow pandas
   ```
3. Start Jupyter:
   ```bash
   jupyter notebook
   ```
4. Open `Spark_complete.ipynb` and run the cells.

Some cells also use shell commands like `!pip install ...` inside the notebook.

## Requirements

- Python 3.x
- `pyspark`
- `pandas` (used in the first few cells)
- `pyarrow` (for Parquet examples)
- Jupyter Notebook / JupyterLab

## Disclaimer

This is only for **learning and practice**. The code and structure are not meant to be a polished or meaningful real-world project.
