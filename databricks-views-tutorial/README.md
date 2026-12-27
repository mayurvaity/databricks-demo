# Databricks Views – Practical Examples

This repository contains practical examples demonstrating different types of views in **Azure Databricks** using SQL and PySpark.

The objective is to understand how views work, their scope and lifetime, and when to use each type.

## 📖 Medium Article

I've written a detailed article explaining the concepts covered in this repository.

**[Understanding Views in Databricks: Regular, Temporary and Global Temporary Views](https://medium.com/@mayurmvaity1/understanding-views-in-databricks-regular-temporary-and-global-temporary-views-66b924a05522?postPublishedType=repub)**

## 📚 Topics Covered

1. **Regular Views (Persistent Views)**
   - Creating and querying regular views using SQL.
   - Understanding view definitions and persistence.

2. **Temporary Views**
   - Creating temporary views using SQL and PySpark.
   - Understanding their scope and lifetime.

3. **Global Temporary Views**
   - Creating global temporary views using SQL and PySpark.
   - Accessing views using the `global_temp` namespace.
   - Understanding their scope and lifetime.

## 📂 Repository Structure

```text
databricks-views-tutorial/
│
├── README.md
├── 01_regular_views.ipynb
├── 02_temporary_views.ipynb
└── 03_global_temporary_views.ipynb
```

Each SQL file contains practical examples using SQL and PySpark.

## 🛠️ Prerequisites

- Azure Databricks workspace.
- Access to Databricks compute.
- Basic knowledge of SQL and Python.
- Permissions to create tables and views.

## 🚀 Getting Started

### Step 1: Create the Employee Table

Create an employee table with sample data before executing the view examples.

### Step 2: Execute the Examples

Execute the three files in the following order:

1. `01_regular_views.ipynb`
2. `02_temporary_views.ipynb`
3. `03_global_temporary_views.ipynb`

## 💻 Technologies Used

- Azure Databricks
- Apache Spark
- Spark SQL
- PySpark
- Delta Lake

## 🎯 Learning Objective

This is a beginner-level hands-on project created as part of my Azure Data Engineering and Databricks learning journey.

The goal is to understand Databricks views through practical implementation rather than just theoretical explanations.

## 👨‍💻 Author

Created as part of my learning journey in Azure Data Engineering and Databricks.

**GitHub Repository:** [databricks-demo](https://github.com/mayurvaity/databricks-demo/tree/main/databricks-views-tutorial)
