# 📊 Data Analyst Internship – Task 1: Data Cleaning and Preprocessing

**Tool Used:** Microsoft Excel  
**Dataset Used:** `data_preprocessing_task.csv` (102 rows)  
**Final Output:** `data_preprocessing_task_cleaned.csv`  

---

## 📝 Objective
To clean and preprocess a raw dataset by identifying and correcting:
- Missing values
- Duplicate records
- Inconsistent formats
- Incorrect data types
- Non-uniform column headers and categorical values

---

## 🧹 Cleaning Steps Performed in Excel

1. **Missing Values:**
   - Used Excel filters and conditional formatting to find blanks in `Age`, `Gender`, `Income`, `Join Date`.
   - Replaced missing `Age` with **average (mean)**.
   - Replaced missing `Income` with **median value**.
   - Left missing `Gender` and `Join Date` blank for further business logic validation.

2. **Duplicate Records:**
   - Used **Data → Remove Duplicates** on all columns.
   - Removed **2 exact duplicate rows**.

3. **Standardization:**
   - Standardized `Gender`:
     - "M", "m" → "Male"
     - "F", "f", "FEMALE" → "Female"
   - Standardized `Country`:
     - Corrected cases (e.g., "usa" → "USA", "INDIA" → "India")

4. **Date Formatting:**
   - Converted `Join Date` column to **`dd-mm-yyyy`** format using custom cell formatting and `=TEXT(DATEVALUE(...))`.

5. **Column Header Cleanup:**
   - Renamed headers to lowercase and snake_case:
     - e.g., `Join Date` → `join_date`, `Income` → `income`.

6. **Data Type Validation:**
   - Ensured `age` and `income` columns were set to **Number**.
   - Ensured `join_date` column was in **Date** format.


