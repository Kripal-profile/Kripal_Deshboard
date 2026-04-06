# 📊 Excel Project Documentation

This project contains multiple sheets with structured data used for analysis and reporting.

## 🔹 Dataset
- **Rows:** 1800
- **Columns:** 10
- **Column Names:** CustomerID, Product, PurchaseDate, Quantity, UnitPrice, CustomerName, ProductCategory, PaymentMethod, ReviewRating, TotalPrice

**Sample Data:**

| CustomerID   | Product   | PurchaseDate        |   Quantity |   UnitPrice | CustomerName   | ProductCategory   | PaymentMethod   |   ReviewRating |   TotalPrice |
|:-------------|:----------|:--------------------|-----------:|------------:|:---------------|:------------------|:----------------|---------------:|-------------:|
| C5361        | Phone     | 2024-03-05 00:00:00 |          8 |      618.83 | Customer C5361 | Office Supplies   | Cash            |              1 |      4950.64 |
| C6231        | Laptop    | 2025-06-21 00:00:00 |          7 |      366.22 | Customer C6231 | Electronics       | Debit Card      |              3 |      2563.54 |
| C7704        | Chair     | 2023-06-25 00:00:00 |          5 |      634.51 | Customer C7704 | Office Supplies   | Credit Card     |              4 |      3172.55 |
| C2923        | Printer   | 2023-09-30 00:00:00 |          3 |      508.63 | Customer C2923 | Office Supplies   | Gift Card       |              1 |      1525.89 |
| C4847        | Monitor   | 2023-04-03 00:00:00 |          4 |      452.06 | Customer C4847 | Electronics       | Credit Card     |              2 |      1808.24 |

---

## 🔹 Data Cleaning & Replation
- **Rows:** 1801
- **Columns:** 20
- **Column Names:** Remove Duplicates,Handling Missing Values,Formet Data Types, Unnamed: 1, Unnamed: 2, Unnamed: 3, Unnamed: 4, Unnamed: 5, Unnamed: 6, Unnamed: 7, Unnamed: 8, Unnamed: 9, Unnamed: 10, Unnamed: 11, Unnamed: 12, Unnamed: 13, Unnamed: 14, Unnamed: 15, Unnamed: 16, Unnamed: 17, Unnamed: 18, Summary

**Sample Data:**

| Remove Duplicates,Handling Missing Values,Formet Data Types   | Unnamed: 1   | Unnamed: 2          | Unnamed: 3   | Unnamed: 4   | Unnamed: 5     | Unnamed: 6      | Unnamed: 7    | Unnamed: 8   | Unnamed: 9   | Unnamed: 10               | Unnamed: 11   | Unnamed: 12   | Unnamed: 13          | Unnamed: 14                  |   Unnamed: 15 |   Unnamed: 16 |   Unnamed: 17 | Unnamed: 18                                  |   Summary |
|:--------------------------------------------------------------|:-------------|:--------------------|:-------------|:-------------|:---------------|:----------------|:--------------|:-------------|:-------------|:--------------------------|:--------------|:--------------|:---------------------|:-----------------------------|--------------:|--------------:|--------------:|:---------------------------------------------|----------:|
| CustomerID                                                    | Product      | PurchaseDate        | Quantity     | UnitPrice    | CustomerName   | ProductCategory | PaymentMethod | ReviewRating | TotalPrice   | Duplicate                 | Missing Value | TotalPrice    | PurchaseDate Formula | UnitPrice With Number Formet |           nan |           nan |           nan | In the Data Cleaning No Duplicate Value Find |       nan |
| C5361                                                         | Phone        | 2024-03-05 00:00:00 | 8            | 618.83       | Customer C5361 | Office Supplies | Cash          | 1            | 4950.64      | No Duplicated Value Found | Not           | 4950.64       | 2024-03-05 00:00:00  | 618.83                       |           nan |           nan |           nan | nan                                          |       nan |
| C6231                                                         | Laptop       | 2025-06-21 00:00:00 | 7            | 366.22       | Customer C6231 | Electronics     | Debit Card    | 3            | 2563.54      | nan                       | Not           | 2563.54       | 2024-03-06 00:00:00  | 618.83                       |           nan |           nan |           nan | nan                                          |       nan |
| C7704                                                         | Chair        | 2023-06-25 00:00:00 | 5            | 634.51       | Customer C7704 | Office Supplies | Credit Card   | 4            | 3172.55      | nan                       | Not           | 3172.55       | 2024-03-07 00:00:00  | 618.83                       |           nan |           nan |           nan | nan                                          |       nan |
| C2923                                                         | Printer      | 2023-09-30 00:00:00 | 3            | 508.63       | Customer C2923 | Office Supplies | Gift Card     | 1            | 1525.89      | nan                       | Not           | 1525.89       | 2024-03-08 00:00:00  | 618.83                       |           nan |           nan |           nan | nan                                          |       nan |

---

## 🔹 Advance Formulas
- **Rows:** 1800
- **Columns:** 14
- **Column Names:** CustomerID, Product, PurchaseDate, Quantity, UnitPrice, CustomerName, ProductCategory, PaymentMethod, ReviewRating, TotalPrice, VLOOKUP, Index-Match, IF condition, Nested IF Condition

**Sample Data:**

| CustomerID   | Product   | PurchaseDate        |   Quantity |   UnitPrice | CustomerName   | ProductCategory   | PaymentMethod   |   ReviewRating |   TotalPrice | VLOOKUP        | Index-Match   | IF condition   | Nested IF Condition   |
|:-------------|:----------|:--------------------|-----------:|------------:|:---------------|:------------------|:----------------|---------------:|-------------:|:---------------|:--------------|:---------------|:----------------------|
| C5361        | Phone     | 2024-03-05 00:00:00 |          8 |      618.83 | Customer C5361 | Office Supplies   | Cash            |              1 |      4950.64 | Customer C5361 | Phone         | Expensive      | High                  |
| C6231        | Laptop    | 2025-06-21 00:00:00 |          7 |      366.22 | Customer C6231 | Electronics       | Debit Card      |              3 |      2563.54 | Customer C6231 | Laptop        | Expensive      | High                  |
| C7704        | Chair     | 2023-06-25 00:00:00 |          5 |      634.51 | Customer C7704 | Office Supplies   | Credit Card     |              4 |      3172.55 | Customer C7704 | Chair         | Expensive      | High                  |
| C2923        | Printer   | 2023-09-30 00:00:00 |          3 |      508.63 | Customer C2923 | Office Supplies   | Gift Card       |              1 |      1525.89 | Customer C2923 | Printer       | Expensive      | High                  |
| C4847        | Monitor   | 2023-04-03 00:00:00 |          4 |      452.06 | Customer C4847 | Electronics       | Credit Card     |              2 |      1808.24 | Customer C4847 | Monitor       | Expensive      | High                  |

---

## 🔹 Charts
- **Rows:** 35
- **Columns:** 37
- **Column Names:** Unnamed: 0, Unnamed: 1, Unnamed: 2, Unnamed: 3, Unnamed: 4, Unnamed: 5, Unnamed: 6, Unnamed: 7, Unnamed: 8, Unnamed: 9, Unnamed: 10, Unnamed: 11, Unnamed: 12, Unnamed: 13, Unnamed: 14, Unnamed: 15, Unnamed: 16, Unnamed: 17, Unnamed: 18, Unnamed: 19, Unnamed: 20, Unnamed: 21, Unnamed: 22, Unnamed: 23, Unnamed: 24, Unnamed: 25, Unnamed: 26, Unnamed: 27, Unnamed: 28, Unnamed: 29, Unnamed: 30, Unnamed: 31, Unnamed: 32, Unnamed: 33, Unnamed: 34, Unnamed: 35, Unnamed: 36

**Sample Data:**

|   Unnamed: 0 |   Unnamed: 1 |   Unnamed: 2 |   Unnamed: 3 |   Unnamed: 4 |   Unnamed: 5 |   Unnamed: 6 |   Unnamed: 7 |   Unnamed: 8 |   Unnamed: 9 |   Unnamed: 10 |   Unnamed: 11 |   Unnamed: 12 |   Unnamed: 13 |   Unnamed: 14 |   Unnamed: 15 |   Unnamed: 16 |   Unnamed: 17 |   Unnamed: 18 |   Unnamed: 19 |   Unnamed: 20 |   Unnamed: 21 |   Unnamed: 22 |   Unnamed: 23 |   Unnamed: 24 |   Unnamed: 25 |   Unnamed: 26 |   Unnamed: 27 |   Unnamed: 28 |   Unnamed: 29 |   Unnamed: 30 |   Unnamed: 31 |   Unnamed: 32 |   Unnamed: 33 |   Unnamed: 34 | Unnamed: 35   | Unnamed: 36     |
|-------------:|-------------:|-------------:|-------------:|-------------:|-------------:|-------------:|-------------:|-------------:|-------------:|--------------:|--------------:|--------------:|--------------:|--------------:|--------------:|--------------:|--------------:|--------------:|--------------:|--------------:|--------------:|--------------:|--------------:|--------------:|--------------:|--------------:|--------------:|--------------:|--------------:|--------------:|--------------:|--------------:|--------------:|--------------:|:--------------|:----------------|
|          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan | nan           | nan             |
|          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan | Row Labels    | Sum of Quantity |
|          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan | Chair         | 1147            |
|          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan | Desk          | 1156            |
|          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan |           nan | Laptop        | 1231            |

---

## 🔹 Deshboard
- **Rows:** 0
- **Columns:** 0
- **Column Names:** 

**Sample Data:**



---

## 🔹 Conditional Formating
- **Rows:** 1800
- **Columns:** 10
- **Column Names:** CustomerID, Product, PurchaseDate, Quantity, UnitPrice, CustomerName, ProductCategory, PaymentMethod, ReviewRating, TotalPrice

**Sample Data:**

| CustomerID   | Product   | PurchaseDate        |   Quantity |   UnitPrice | CustomerName   | ProductCategory   | PaymentMethod   |   ReviewRating |   TotalPrice |
|:-------------|:----------|:--------------------|-----------:|------------:|:---------------|:------------------|:----------------|---------------:|-------------:|
| C5361        | Phone     | 2024-03-05 00:00:00 |          8 |      618.83 | Customer C5361 | Office Supplies   | Cash            |              1 |      4950.64 |
| C6231        | Laptop    | 2025-06-21 00:00:00 |          7 |      366.22 | Customer C6231 | Electronics       | Debit Card      |              3 |      2563.54 |
| C7704        | Chair     | 2023-06-25 00:00:00 |          5 |      634.51 | Customer C7704 | Office Supplies   | Credit Card     |              4 |      3172.55 |
| C2923        | Printer   | 2023-09-30 00:00:00 |          3 |      508.63 | Customer C2923 | Office Supplies   | Gift Card       |              1 |      1525.89 |
| C4847        | Monitor   | 2023-04-03 00:00:00 |          4 |      452.06 | Customer C4847 | Electronics       | Credit Card     |              2 |      1808.24 |

---

## 🔹 Summary
- **Rows:** 82
- **Columns:** 11
- **Column Names:** Unnamed: 0, Unnamed: 1, Unnamed: 2, Unnamed: 3, Unnamed: 4, Unnamed: 5, Unnamed: 6, Unnamed: 7, Unnamed: 8, Unnamed: 9, Unnamed: 10

**Sample Data:**

|   Unnamed: 0 |   Unnamed: 1 |   Unnamed: 2 |   Unnamed: 3 |   Unnamed: 4 |   Unnamed: 5 |   Unnamed: 6 |   Unnamed: 7 |   Unnamed: 8 |   Unnamed: 9 | Unnamed: 10                          |
|-------------:|-------------:|-------------:|-------------:|-------------:|-------------:|-------------:|-------------:|-------------:|-------------:|:-------------------------------------|
|          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan | nan                                  |
|          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan | Overall Summary Of My Project        |
|          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan | nan                                  |
|          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan | 2. Data Cleaning & Preparation Sheet |
|          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan |          nan | nan                                  |

---

### 📌 Key Features
- Data Cleaning & Preparation
- Data Analysis using formulas
- Pivot Tables & Visualization
- Dashboard-ready dataset

### 🚀 Usage
Use this dataset for Excel practice, analysis, and dashboard creation.


# Author : 

Kripal Prajapati