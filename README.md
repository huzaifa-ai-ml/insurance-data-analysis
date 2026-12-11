# Insurance Data Analysis 📊

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)
![Scikit--learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

---

## 📋 Overview

**Insurance Data Analysis** is an exploratory data analysis and preprocessing project focused on understanding the factors associated with medical insurance charges.

Using Python and popular data science libraries, the project explores the dataset, examines relationships between numerical and categorical variables, handles data quality issues, and prepares a structured dataset for potential future machine learning applications.

The analysis combines statistical techniques and data visualization to investigate how factors such as age, BMI, smoking status, gender, number of children, and geographical region relate to medical insurance charges.

Key highlights include:

- **Exploratory Data Analysis (EDA)** — examines dataset structure, distributions, and variable relationships.
- **Data Cleaning** — checks for missing values, identifies duplicates, and prepares the dataset.
- **Categorical Encoding** — converts categorical variables into numerical representations.
- **Feature Engineering** — creates BMI categories to explore additional patterns in the data.
- **Pearson Correlation Analysis** — investigates linear relationships between numerical features and insurance charges.
- **Chi-Square Test of Independence** — examines associations between categorical variables and categorized insurance charges.
- **Feature Selection** — uses statistical findings to guide the selection of a reduced set of features.
- **Feature Scaling** — applies StandardScaler to selected numerical features.

---

## 🏗️ Features

### 📊 Exploratory Data Analysis

- **Dataset Overview** — examines dataset dimensions, column information, and data types.
- **Statistical Summary** — explores descriptive statistics for numerical features.
- **Missing Value Analysis** — identifies missing observations.
- **Distribution Analysis** — visualizes numerical variables using histograms.
- **Categorical Analysis** — examines categorical variables using count plots.
- **Outlier Exploration** — uses box plots to inspect numerical feature distributions.
- **Correlation Heatmap** — visualizes relationships between numerical variables.

### 🧹 Data Cleaning & Preprocessing

- **Duplicate Detection** — identifies and removes duplicate records.
- **Data Validation** — checks the dataset for missing values and inconsistencies.
- **Binary Encoding** — converts gender and smoking status into numerical values.
- **One-Hot Encoding** — transforms categorical region values into separate features.
- **Column Renaming** — uses descriptive names for encoded variables.

### ⚙️ Feature Engineering

- **BMI Categorization** — divides BMI values into Underweight, Normal, Overweight, and Obese categories.
- **Categorical Transformation** — converts engineered BMI categories into numerical features.
- **Feature Expansion** — creates additional columns through one-hot encoding.

### 📈 Statistical Feature Selection

- **Pearson Correlation** — evaluates linear relationships between numerical features and insurance charges.
- **Chi-Square Test** — investigates associations between categorical features and categorized insurance charges.
- **Hypothesis Testing** — evaluates statistical significance using a 0.05 significance level.
- **Feature Comparison** — considers statistical results when selecting potentially relevant features.
- **Reduced Feature Set** — prepares a smaller dataset for potential future analysis.

### 📏 Feature Scaling

- **StandardScaler** — standardizes selected numerical features.
- **Scaled Dataset** — creates a separate scaled copy while retaining the original feature values.

---

## 💻 Technologies Used

### **Programming Language**

- [**Python**](https://www.python.org/) — primary programming language for data analysis and preprocessing.

### **Data Processing & Analysis**

- [**Pandas**](https://pandas.pydata.org/) — data manipulation, cleaning, transformation, and analysis.

### **Data Visualization**

- [**Matplotlib**](https://matplotlib.org/) — data visualization and statistical plotting.
- [**Seaborn**](https://seaborn.pydata.org/) — statistical visualizations, including histograms, count plots, box plots, and correlation heatmaps.

### **Machine Learning & Statistics**

- [**Scikit-learn**](https://scikit-learn.org/) — feature scaling using StandardScaler.
- [**SciPy**](https://scipy.org/) — statistical analysis, including Pearson correlation and Chi-Square testing.

### **Development Environment**

- [**Jupyter Notebook**](https://jupyter.org/) — interactive notebook environment for analysis and experimentation.
- [**Git & GitHub**](https://github.com/) — version control and source code management.

---

## 🔬 Project Methodology

The project follows a structured data analysis and preprocessing workflow.

### **1. Exploratory Data Analysis (EDA)**

The dataset is initially examined to understand its structure, data types, statistical properties, and overall characteristics.

Both numerical and categorical variables are explored through visualizations to identify distributions, patterns, and potential outliers.

### **2. Data Cleaning & Preprocessing**

The dataset is checked for missing values and duplicate records. Duplicate entries are removed, and categorical variables are transformed into numerical representations using binary encoding and one-hot encoding.

### **3. Feature Engineering**

BMI values are grouped into four categories:

- Underweight
- Normal
- Overweight
- Obese

These categories are then transformed into numerical features using one-hot encoding.

### **4. Feature Selection**

Two statistical techniques are used to investigate the relationship between dataset features and medical insurance charges.

**Pearson Correlation Analysis**

Pearson correlation is used to measure the strength and direction of linear relationships between numerical features and insurance charges.

**Chi-Square Test of Independence**

The Chi-Square test is used to investigate associations between categorical features and categorized insurance charges.

Insurance charges are divided into quartiles for the categorical analysis. Statistical significance is evaluated using an alpha level of 0.05.

### **5. Final Feature Selection**

The statistical findings are considered when selecting a reduced set of features for further analysis.

The selected features include:

- `age`
- `is_female`
- `bmi`
- `children`
- `is_smoker`
- `charges`
- `region_southeast`
- `bmi_category_Obese`

This selection represents an exploratory feature-selection approach and is not intended to establish an optimal feature set for a predictive model.

### **6. Feature Scaling**

StandardScaler is applied to the selected numerical features:

- `age`
- `bmi`
- `children`

The scaled values are stored in a separate DataFrame, preserving the original dataset.

> **Note:** For future predictive modelling, the scaler should be fitted using training data only to avoid data leakage.

---

## 📁 Repository Structure

```text
insurance-data-analysis/
│
├── insurance_analysis.ipynb    # Main Jupyter Notebook
├── insurance.csv               # Original insurance dataset
│
├── .gitignore                  # Git ignored files and folders
├── requirements.txt            # Python dependencies
├── LICENSE                     # Project license
└── README.md                   # Project documentation
```

---

## 🚀 Getting Started

### **Prerequisites**

- **Python 3.10+**
- **Git**
- **pip** package manager
- **Jupyter Notebook** or **JupyterLab**

### **1. Clone the Repository**

```bash
git clone https://github.com/huzaifa-ai-ml/insurance-data-analysis.git
cd insurance-data-analysis
```

### **2. Create a Virtual Environment**

**Windows (PowerShell):**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python -m venv .venv
source .venv/bin/activate
```

### **3. Install Dependencies**

```bash
python -m pip install -r requirements.txt
```

### **4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

Alternatively, use JupyterLab:

```bash
jupyter lab
```

### **5. Run the Analysis**

Open `insurance_analysis.ipynb` in Jupyter Notebook or JupyterLab.

Run the notebook cells sequentially to reproduce the data analysis, preprocessing, statistical testing, feature selection, and scaling workflow.

> **Important:** Keep `insurance.csv` in the project root directory so the notebook can load the dataset using its relative path.

---

## 📂 Dataset

The project uses the `insurance.csv` dataset, containing information about individuals and their medical insurance charges.

The dataset includes the following features:

| Feature | Description |
|---|---|
| `age` | Age of the individual |
| `sex` | Gender of the individual |
| `bmi` | Body Mass Index |
| `children` | Number of children covered by insurance |
| `smoker` | Smoking status |
| `region` | Residential region |
| `charges` | Individual medical insurance charges |

The dataset is used to explore how demographic and lifestyle-related variables are associated with medical insurance charges.

---

## 📄 License

This project is licensed under the **MIT License** — see the `LICENSE` file for details.

---

## ✍️ Author

**Muhammad Huzaifa Karim**

[GitHub Profile](https://github.com/huzaifakarim1) · [LinkedIn](https://www.linkedin.com/in/muhammad-huzaifa-karim)

---

## 🙏 Acknowledgments

- **Pandas** — data manipulation and analysis.
- **Matplotlib & Seaborn** — data visualization.
- **Scikit-learn** — feature scaling and preprocessing utilities.
- **SciPy** — statistical testing and analysis.
- **Jupyter** — interactive data analysis environment.

---

## 🌟 Show Your Support

If you found this project useful, please consider:

- ⭐ Starring the repository.
- 🐛 Reporting issues or suggesting improvements.
- 💡 Sharing ideas for further analysis.

---

© 2026 Muhammad Huzaifa Karim