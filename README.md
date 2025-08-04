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

---

## ✅ Final Deliverables

| File Name                          | Description                         |
|-----------------------------------|-------------------------------------|
| `data_preprocessing_task.csv`     | Raw input data (before cleaning)    |
| `data_preprocessing_task_cleaned.csv` | Cleaned and formatted dataset        |
| `README.md`                       | Documentation of the cleaning steps |

---

## 🙌 Learning Outcome
This task helped me build hands-on experience in identifying and fixing real-world data issues using Excel. I gained confidence in:
- Handling nulls, duplicates, and formatting errors
- Using Excel’s data cleaning features
- Preparing a dataset for analysis or visualization

---

## 🔼 How to Upload on GitHub (Step-by-Step)

1. **Go to [GitHub](https://github.com/)** and sign in.

2. Click **"New repository"** (top-right).

3. Fill the details:
   - Repository name: `excel-data-cleaning-task1`
   - Description: `Data Analyst Internship Task 1 – Data Cleaning in Excel`
   - Check ✅ **"Add a README file"**
   - Click **Create repository**

4. **Upload your files:**
   - On the repo page, click `Add file` → `Upload files`
   - Drag and drop:
     - `data_preprocessing_task.csv`
     - `data_preprocessing_task_cleaned.csv`
     - (Replace the existing README file with the one I gave you)
   - Click **Commit changes**

5. **Copy the repo URL** and paste it into the Google Form:  
   🔗 [Submit Here](https://forms.gle/o2uMAByM719GzebC7)