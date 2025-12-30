# Excel-Capstone-Legacy-Migration-Day10

# 🧩 Capstone Project – The Legacy Migration (Excel)

## 📌 Project Overview

**The Legacy Migration** is a comprehensive Excel capstone project designed as a **full stress test** of core Excel skills, including **data cleaning, referencing, extraction, formatting, and reporting**.

This project simulates a **real-world business scenario** where poorly maintained legacy data must be cleaned, transformed, and migrated into a standardized format.

## 🎯 Objective

To migrate messy legacy Excel data into a clean, structured, and professional format that aligns with organizational standards.

This capstone validates proficiency in:

* Data cleaning & preparation
* Text extraction techniques
* Formatting & presentation
* Workbook structuring
* Real-world Excel problem solving

### Raw Data Issues

* Headers start at **Row 4** (junk data above)
* Phone numbers stored in **inconsistent formats**

  * `91-987xxxxx`
  * `987xxxxx`
* Product data mixed together

  * Example: `PROD_001_Widget`
* Multiple **blank rows**
* No unique identifier column
  
## ⚔️ The Gauntlet (Task Breakdown)

### 🔹 Phase 1: Structure

* Deleted top **3 junk rows**
* Removed all blank rows using **Go To Special**
* Inserted a new **Column A** for `ID`

### 🔹 Phase 2: Extraction

* Extracted **numeric product ID**

  * From `PROD_001_Widget` → `001`
* Extracted **product name**

  * From `PROD_001_Widget` → `Widget`
* Applied text functions and referencing techniques

### 🔹 Phase 3: Formatting

* Standardized phone numbers to:
* 
  +91-#####-#####
  
* Formatted ID column to display:

  ID-001
  
### 🔹 Phase 4: Reporting & Delivery

* Moved cleaned sheet to a **new workbook**
* Created **2 additional copies** of the sheet
* Grouped all 3 sheets
* Added a **“Confidential” watermark** using WordArt


## 🛠 Tools & Techniques Used

* Microsoft Excel
* Go To Special
* Text Functions (MID)
* Cell Referencing
* Custom Formatting
* Sheet Grouping
* WordArt Watermarking


## ✅ Final Deliverable

* Day10_Capstone.xlsx**

  * Cleaned
  * Structured
  * Standardized
  * Presentation-ready
  * 
## 📈 Skills Demonstrated

* Data Cleaning & Transformation
* Real-world Excel problem solving
* Text parsing & extraction
* Professional formatting standards



