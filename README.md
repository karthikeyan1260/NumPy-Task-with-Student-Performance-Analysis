# 📊 NumPy Student Performance Analysis

A Python-based data analysis project using **NumPy** to analyze student marks, calculate averages, identify top performers, filter students based on conditions, handle missing values, and generate performance rankings.

## 📌 Project Overview

This project explores the power of NumPy for numerical computation and data analysis through a student performance dataset.

It uses a NumPy array containing marks for 12 students across four subjects:

- Python
- SQL
- Statistics
- NumPy

The project demonstrates how NumPy makes calculations, data manipulation, filtering, and analysis more efficient using array-based operations.

## 🎯 Problem Statement

Analyzing student performance manually can be time-consuming when calculating averages, identifying top-performing students, comparing subject scores, filtering results, and handling missing data.

This project aims to simplify these tasks using NumPy's array operations, aggregation functions, indexing, filtering, and sorting capabilities.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Programming language |
| NumPy | Numerical computation and data analysis |
| Jupyter Notebook | Interactive development environment |

## ⚙️ Features

- Generate student marks using NumPy random number generation
- Calculate individual student averages
- Calculate subject-wise averages
- Identify students meeting a performance threshold
- Find the highest and lowest marks in each subject
- Identify the student with the highest overall average
- Filter students based on Python marks
- Add bonus marks to SQL scores with a maximum cap of 100
- Handle missing values using subject-wise mean imputation
- Rank students by average score in descending order
- Calculate the percentage of students meeting a score threshold
- Demonstrate NumPy arrays, indexing, slicing, and vectorized operations

## 🔄 How It Works

1. Generate a dataset of student marks using NumPy.
2. Store subject names in a NumPy array.
3. Calculate student-wise and subject-wise averages.
4. Apply conditions to identify eligible students.
5. Find maximum and minimum scores for each subject.
6. Identify the top-performing student.
7. Filter students based on Python scores.
8. Apply SQL bonus marks while limiting scores to 100.
9. Handle missing values by replacing them with subject-wise averages.
10. Sort students according to their average scores.
11. Calculate the percentage of students meeting the required average.

## 🧠 NumPy Concepts Practiced

- Array creation using `np.array()`
- Random number generation using `np.random.default_rng()`
- Array indexing and slicing
- Axis-based calculations
- `mean()`, `max()`, and `min()`
- Boolean masking
- `np.where()`
- `np.argmax()`
- `np.argsort()`
- `np.clip()`
- `np.nanmean()`
- `np.isnan()`
- Vectorized operations

## 📂 Project Structure

```text
NumPy-Student-Performance-Analysis/
│
├── Numpy Task.ipynb
└── README.md
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/NumPy-Student-Performance-Analysis.git
```

### 2. Navigate to the Project Directory

```bash
cd NumPy-Student-Performance-Analysis
```

### 3. Install NumPy

```bash
pip install numpy
```

### 4. Install Jupyter Notebook (if required)

```bash
pip install notebook
```

### 5. Run the Notebook

```bash
jupyter notebook
```

Open `Numpy Task.ipynb` and run the cells to explore the analysis.

## 📈 Learning Outcomes

By completing this project, I gained hands-on experience with:

- Numerical computing using NumPy
- Working with 1D and 2D arrays
- Data filtering and conditional operations
- Statistical calculations
- Handling missing data
- Sorting and ranking datasets
- Efficient vectorized computation
- Building a foundation for data analysis and machine learning

## 🌍 Real-World Applications

- Academic performance analysis
- Student ranking and evaluation
- Educational data analytics
- Exam result processing
- Identifying students who may need academic support
- Subject-wise performance comparison
- Data cleaning and preprocessing for machine learning

## 👨‍💻 Author

**Karthikeyan**

Learning Python, NumPy, Data Analysis, and Machine Learning.

---

⭐ If you find this project useful, feel free to star the repository!
