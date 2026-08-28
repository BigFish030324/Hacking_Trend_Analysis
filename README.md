# Web Hacking Trends Analysis

An exploratory data analysis and statistical testing project investigating the impact of server downtime, operating system vulnerabilities, and revenue loss during web defacement attacks. This project is purely analytical, focusing on robust data handling, statistical modeling, and hypothesis testing using R.

---

## Technical Stack

* **Language:** R
* **Environment:** RStudio

---

## Prerequisites for Execution
* R (v4.0 or higher)
* RStudio *or any other compatible IDEs*

---

## Core Methodology

### 1. Data Preprocessing
* **Data Cleaning:** Standardized categorical variables, specifically aligning and correcting country names to ensure accurate geographical grouping.
* **Imputation:** Handled missing dataset values utilizing Multiple Imputation by Chained Equations (MICE) to preserve statistical integrity without discarding rows.
* **Transformation:** Applied mathematical transformations to normalize highly skewed data distributions for accurate parametric testing.

### 2. Exploratory Data Analysis (EDA)
* Investigated univariate and multivariate trends across different hacking attributes, including operating system families (e.g., Linux vs. Windows) and temporal attack patterns.

### 3. Statistical Testing
* **Hypothesis Evaluation:** Executed Analysis of Covariance (ANCOVA) to determine the statistical significance of complex relationships, specifically modeling the impact of server downtime of different OS families towards revenue loss across various years.

---

## Documentation
The full report can be accessed [here](PFDA%20Report%20-%20Final.pdf).
