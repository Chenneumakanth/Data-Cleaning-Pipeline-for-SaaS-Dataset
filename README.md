# SaaS Customer Data Management and Analysis

## 📌 Project Overview

This project is a Python-based **SaaS Customer Data Management and Analysis System**. It manages customer information, validates and cleans data, removes duplicate records, standardizes dates, performs basic analysis, and generates output files.

The project demonstrates practical Python concepts including **lists, dictionaries, sets, functions, classes, exception handling, data validation, and file handling**.

## 🎯 Objectives

* Add and manage customer records.
* Validate customer input.
* Clean missing and invalid data.
* Detect and remove duplicate records.
* Standardize signup dates.
* Analyze customer plans, fees, and usage.
* Export cleaned data for further use.

## 📊 Customer Data

The project uses the following fields:

* `customer_id` – Unique customer ID
* `name` – Customer name
* `signup_date` – Customer signup date
* `plan` – Basic, Pro, or Enterprise
* `monthly_fee` – Monthly subscription fee
* `usage_hours` – Customer usage hours

## 🔄 Key Features

### Customer Input

Users can add new customers by entering their name, signup date, plan, monthly fee, and usage hours. Input validation prevents invalid values.

### Data Cleaning

The `SaaS_Customer` class validates customer records and handles missing or invalid values. The `word2number` library is also used to convert numbers written as words into numeric values.

### Duplicate Removal

Python sets are used to identify duplicate customer records and remove them from the dataset.

### Date Standardization

Different date formats are converted into the standard:

```text
YYYY-MM-DD
```

### Data Analysis

The program calculates:

* Total number of customers
* Average monthly fee
* Total usage hours
* Plan distribution
* Customers with usage below 50 hours

## 💾 Output Files

The program generates:

* **`saas_customers_cleaned.csv`** – Contains cleaned customer records.
* **`plan_summary.txt`** – Contains the distribution of customers across subscription plans.

## 🛠️ Technologies Used

* Python
* `datetime`
* `csv`
* `word2number`

Install the required package:

```bash
pip install word2number
```

## 🧠 Concepts Demonstrated

* Lists, dictionaries, and sets
* Functions
* Classes and objects
* Loops and conditions
* Exception handling
* Data validation and cleaning
* Date formatting
* CSV and text file handling

## ▶️ How to Run

1. Open the Python file or Jupyter Notebook.
2. Install `word2number`.
3. Run the code from top to bottom.
4. Enter customer details when prompted.
5. Review the generated CSV and TXT files.

## 👩‍💻 Author

**Chenny**

Created for educational purposes to practice **Python programming and data analysis**.
