# 🍽️ Swiggy Data Warehouse Analysis Project | MySQL

## 📌 Project Overview

This project focuses on building a complete **Data Warehouse solution** using the Swiggy food delivery dataset in MySQL. The objective of this project is to transform raw transactional data into a structured **Star Schema** model to perform business analysis and generate valuable insights.

The project covers the complete data pipeline including:

* Data Import
* Data Cleaning
* Data Validation
* Duplicate Detection and Removal
* Dimensional Modeling
* Fact and Dimension Table Creation
* KPI Analysis
* Business Insights Generation

---

## 🛠️ Technologies Used

* MySQL
* SQL
* Data Warehousing
* ETL Process
* Star Schema Modeling
* Dimensional Modeling
* Data Cleaning
* Data Validation
* Business Intelligence Concepts

---

## 📂 Dataset Information

The dataset contains food ordering information from multiple cities and restaurants including:

* State
* City
* Order Date
* Restaurant Name
* Location
* Category
* Dish Name
* Price
* Rating
* Rating Count

---

## 🔄 ETL Process

### 1️⃣ Data Loading

The CSV dataset was imported into MySQL using `LOAD DATA INFILE`.

### 2️⃣ Data Cleaning

The following cleaning operations were performed:

* Converted Order Date from VARCHAR to DATE format.
* Checked NULL values in all columns.
* Checked blank records.
* Identified duplicate records.
* Removed duplicate rows using Window Functions.

### 3️⃣ Data Validation

Data validation checks included:

* NULL Value Detection
* Blank Value Detection
* Duplicate Record Detection
* Data Type Validation

---

## 🏗️ Data Warehouse Design

The project follows a **Star Schema Architecture**.

### Dimension Tables

#### 📅 dim_date

Stores all date-related information.

Columns:

* date_id
* full_date
* year
* month
* month_name
* quarter
* day_num
* week_num

#### 📍 dim_location

Stores geographical information.

Columns:

* location_id
* state
* city
* location

#### 🍴 dim_restaurant

Stores restaurant information.

Columns:

* restaurant_id
* restaurant_name

#### 🍕 dim_category

Stores cuisine categories.

Columns:

* category_id
* category

#### 🍜 dim_dish

Stores dish information.

Columns:

* dish_id
* dish_name

---

### Fact Table

#### 📊 fact_swiggy_orders

Stores transactional metrics and foreign keys to dimension tables.

Columns:

* order_id
* date_id
* price
* rating
* rating_count
* location_id
* restaurant_id
* category_id
* dish_id

---

## 📈 Key Performance Indicators (KPIs)

The following KPIs were calculated:

* Total Orders
* Total Revenue
* Average Dish Price
* Average Rating

---

## 📊 Business Analysis Performed

### Time Analysis

* Monthly Order Trends
* Quarterly Order Trends
* Yearly Order Trends
* Orders by Day of Week

### Location Analysis

* Top Cities by Order Volume
* Top Cities by Revenue
* Top States by Revenue

### Restaurant Analysis

* Top Restaurants by Revenue

### Category Analysis

* Top Categories by Order Volume
* Cuisine Performance Analysis

### Dish Analysis

* Most Ordered Dishes

### Customer Feedback Analysis

* Rating Distribution
* Average Rating by Category

---

## 📌 Key Learnings

Through this project, I gained practical experience in:

* Data Warehousing
* Star Schema Design
* ETL Development
* SQL Window Functions
* Data Cleaning Techniques
* Business Analysis
* KPI Development
* Dimensional Modeling

---

## 🚀 Project Outcome

This project converts raw Swiggy transactional data into a structured analytical model that can be directly connected with visualization tools such as:

* Power BI
* Tableau
* Excel Dashboards

The resulting warehouse enables fast reporting and deeper business insights for decision making.

---

## 👨‍💻 Author

**Ghulam Mujtaba**

Aspiring Data Analyst skilled in:

* SQL
* MySQL
* Excel
* Power BI
* Python
* Pandas
* NumPy
* Matplotlib
* Data Cleaning
* Data Visualization
* Data Warehousing
* ETL Development

---
## ⭐ If you found this project useful, consider giving it a star.
