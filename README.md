# 📊 Employee Data Analysis using Pandas

## 📌 Project Overview

This project demonstrates how to perform **Exploratory Data Analysis (EDA)** using Python and the Pandas library. The dataset contains employee information such as education, age, city, payment tier, work experience, and employee attrition status. The project focuses on reading the dataset, exploring the data, performing statistical analysis, filtering records, grouping data, creating visualizations, and exporting processed results.

---

## 🎯 Objectives

- Read a CSV dataset using Pandas
- Explore the dataset structure
- Perform descriptive statistical analysis
- Filter and sort data
- Group data for meaningful insights
- Visualize employee information using charts
- Export processed datasets

---

## 📂 Dataset Information

The dataset contains the following columns:

| Column Name               | Description                               |
| ------------------------- | ----------------------------------------- |
| Education                 | Employee education level                  |
| JoiningYear               | Year the employee joined                  |
| City                      | Employee working city                     |
| PaymentTier               | Salary tier assigned to employee          |
| Age                       | Employee age                              |
| Gender                    | Employee gender                           |
| EverBenched               | Whether the employee was ever benched     |
| ExperienceInCurrentDomain | Experience in current domain (years)      |
| LeaveOrNot                | Employee attrition (0 = Stayed, 1 = Left) |

---

## 🛠 Technologies Used

- Python 3
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

## 📁 Project Structure

```text
NextGenZTech_Pandas_Basic_Analysis/
│
├── data/
│   └── Employee.csv
│
├── notebook/
│   └── Project01_Pandas_Basic_Analysis.ipynb
│
├── output/
│   ├── AgeAbove30.csv
│   ├── FemaleEmployees.csv
│   ├── EmployeesLeft.csv
│   └── SummaryStatistics.csv
│
├── images/
│   ├── AgeHistogram.png
│   ├── CityEmployeeCount.png
│   ├── PaymentTierDistribution.png
│   └── LeaveDistribution.png
│
└── README.md
```

---

## 📊 Data Analysis Performed

### Dataset Exploration

- Loaded CSV dataset
- Displayed first and last records
- Checked dataset dimensions
- Viewed column names
- Inspected data types
- Generated dataset summary

### Statistical Analysis

- Mean
- Median
- Minimum
- Maximum
- Count
- Descriptive statistics

### Data Filtering

- Employees older than 30
- Female employees
- Employees by Payment Tier
- Employees who left the company
- Employees who stayed

### Data Grouping

- Average age by city
- Average experience by city
- Average payment tier by gender
- Employee leave count by city

### Data Export

- Exported filtered datasets
- Exported summary statistics

---

## 📈 Visualizations

The following charts were created:

- 📊 Age Distribution Histogram
- 📊 City-wise Employee Count
- 📊 Payment Tier Distribution
- 🥧 Leave vs Not Leave Pie Chart

---

## 📌 Key Insights

- Analyzed employee age distribution.
- Compared employee count across different cities.
- Observed payment tier distribution among employees.
- Identified employee attrition using the LeaveOrNot column.
- Generated summary statistics for numerical columns.
- Created filtered datasets for further analysis.

---

## ▶️ How to Run

### 1. Clone Repository

```bash
git clone https://github.com/your-username/NextGenZTech_Pandas_Basic_Analysis.git
```

### 2. Install Required Libraries

```bash
pip install pandas numpy matplotlib
```

### 3. Open Jupyter Notebook

```bash
jupyter notebook
```

### 4. Run the notebook

Execute all notebook cells in sequence.

---

## 📚 Learning Outcomes

Through this project, I learned:

- Reading CSV files using Pandas
- Exploring datasets
- Descriptive statistics
- Data filtering and sorting
- GroupBy operations
- Data visualization with Matplotlib
- Exporting processed datasets
- Basic Exploratory Data Analysis (EDA)

---

## 🚀 Future Improvements

- Add Seaborn visualizations
- Interactive dashboards using Plotly
- Data Cleaning module
- Feature Engineering
- Machine Learning prediction model

---

## 👨‍💻 Author

**Raj Prajapati**

Master's Student in Data Science

Passionate about Data Analytics, Machine Learning, Artificial Intelligence, and Large Language Models (LLMs).

---

## ⭐ Internship

**NextGenZ Tech — Data Science Internship**

Project 01: **Pandas CSV Reader & Basic Analysis**
