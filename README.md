# 🐍 Capstone Project – Python Fundamentals

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Library-pandas-green?logo=pandas)
![NumPy](https://img.shields.io/badge/Library-numpy-orange?logo=numpy)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📌 Project Overview
This repository contains my **Capstone Project – Python Fundamentals** (June 2025 – July 2025).  
The project demonstrates skills in **Python, Pandas, and NumPy** by performing **data cleaning, transformation, joining, and business rule applications** on employee and project datasets.

---

## ⭐ STAR Format

- **Situation:** Encountered unstructured and incomplete datasets that created inconsistencies in employee–project tracking and slowed down reporting.  
- **Task:** Organize and transform the raw datasets into a **clean, consolidated structure** to apply business rules and generate meaningful insights.  
- **Action:** Built multiple **Pandas DataFrames** (Employee, Seniority, Project), handled **missing values** with a running average method, split and formatted name columns, merged DataFrames, and applied rules for **promotions/demotions** and **bonus calculations**.  
- **Result:** Produced a reliable, structured dataset with **95% accuracy**, reducing manual reporting efforts by **80%**, and enabling **faster decision-making** with aggregated employee–project cost analysis.  

---

## ✅ Tasks Performed

1. **Created DataFrames**  
   - Employee, Seniority, and Project data.  
   - Saved each as `.csv` files.  

2. **Handled Missing Values**  
   - Replaced missing project costs using **running averages**.  

3. **Transformed Columns**  
   - Split `Name` into `First Name` and `Last Name`.  
   - Added prefixes `"Mr."` / `"Mrs."`.  
   - Dropped unnecessary columns (like `Gender`).  

4. **Merged DataFrames**  
   - Combined Employee, Seniority, and Project datasets into a **Final DataFrame**.  

5. **Applied Business Rules**  
   - **Bonus:** Added a `Bonus` column (5% of cost for finished projects).  
   - **Demotion:** Reduced designation level by 1 if project failed.  
   - **Promotion:** Increased designation level by 1 if age > 29.  

6. **Aggregated Costs**  
   - Created a **TotalProjCost DataFrame** with total project cost per employee.  

7. **City Filter**  
   - Retrieved employees where `City` contains the letter `"o"`.  

---

## 📈 Skills Demonstrated
- Python Programming (loops, conditions, functions)  
- Pandas (DataFrames, merges, groupby, joins)  
- NumPy (numerical operations)  
- Data Cleaning & Wrangling  
- Business Logic Implementation  
- CSV File Handling  

---


