# Week 2 Assignment – Data Preprocessing on Titanic Dataset

**Name:** Daniel Yaw Dadzie  
**Course:** Machine Learning & AI  

---

## 📌 Overview
This assignment demonstrates essential data preprocessing steps on the Titanic dataset.  
The goal is to clean and prepare the data for further machine learning analysis.

---

## 🔑 Tasks Performed
1. **Handling Missing Values**
   - `Age`: Filled with **median** (robust against outliers, distribution not normal).
   - `Embarked`: Filled with **mode** (most frequent value, suitable for categorical data).
   - Verified with `isnull().sum()` → ✅ No missing values remain.

2. **Checking for Duplicates**
   - Used `train_data.duplicated().sum()`
   - Result → **0 duplicates** found, meaning all passenger entries are unique.

3. **Outlier Detection (Fare)**
   - Applied **Interquartile Range (IQR)** method.
   - Found several high `Fare` values (wealthy passengers in 1st class).
   - Decision: **Keep outliers**, as they represent genuine ticket price variation.

---

## 📊 Justifications
- **Median for Age**: Chosen because Age is skewed, and median is less affected by extreme values.  
- **Mode for Embarked**: Logical for categorical features.  
- **Outliers in Fare**: Retained, since they reflect true economic diversity among Titanic passengers.  

---

## ✅ Conclusion
The dataset is now:
- Free from missing values  
- Free from duplicate records  
- Cleaned and ready for **feature engineering** and **model building**  

---

## 📂 Files Submitted
- `DanielYawDadzie_Week2_Assignment.ipynb` → Main notebook with code and explanations  
- `README.md` → This file (summary of assignment and methodology)  

---

## ⚙️ How to Run

1. **Clone or download the project folder**  
   Place the provided `train.csv`, `.ipynb` notebook, and `README.md` in the same directory.

2. **Set up Python environment**  
   - Install [Python 3.8+](https://www.python.org/downloads/)  
   - Recommended: Create a virtual environment  
     ```bash
     python -m venv venv
     source venv/bin/activate   # On Mac/Linux
     venv\Scripts\activate      # On Windows
     ```

3. **Install required libraries**  
   Run the following:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
Run the Jupyter Notebook

``bash
Copy code
jupyter notebook
Open DanielYawDadzie_Week2_Assignment.ipynb

Run cells in order

👤 Author

Daniel Yaw Dadzie
Email: ddadzie120@gmail.com

📄 License

This project is licensed under the MIT License.
You are free to use, copy, modify, and distribute this project, as long as proper credit is given.

