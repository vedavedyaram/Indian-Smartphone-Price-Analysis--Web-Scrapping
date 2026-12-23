# 📱 Indian Smartphone Price Analysis
### Web Scraping | Data Cleaning | Exploratory Data Analysis | Data Visualization | Hypothesis Testing

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Selenium](https://img.shields.io/badge/Web_Scraping-Selenium-green)
![Pandas](https://img.shields.io/badge/Data_Analysis-Pandas-purple)
![NumPy](https://img.shields.io/badge/Numerical_Computing-NumPy-blue)
![Matplotlib](https://img.shields.io/badge/Visualization-Matplotlib-orange)
![Seaborn](https://img.shields.io/badge/Visualization-Seaborn-teal)
![SciPy](https://img.shields.io/badge/Statistics-SciPy-blue)
![Project](https://img.shields.io/badge/Project-Completed-success)

---

## 📌 1. Project Overview

Indian Smartphone Price Analysis is a Data Analytics project developed using Python, Selenium, Pandas, NumPy, Matplotlib, Seaborn and SciPy.

The main objective of this project is to collect smartphone information from Flipkart using automated web scraping techniques and perform detailed data analysis to understand smartphone pricing patterns and specifications in the Indian market.

The project involves collecting smartphone information, cleaning raw data, handling missing values, performing Exploratory Data Analysis (EDA), creating statistical visualizations and conducting hypothesis testing.

It focuses on understanding how smartphone specifications such as RAM, storage, battery and processor relate to selling prices across different brands.

This project demonstrates how raw website data can be transformed into meaningful information to support customer purchasing decisions and business analysis.

---

## 🎯 2. Business Problem

Indian smartphone buyers often face difficulties when selecting the right smartphone because different brands offer similar features at different prices.

Some of the major challenges include:

- Comparing smartphone prices across different brands is time-consuming.
- Understanding how RAM and storage affect smartphone prices can be difficult.
- Different smartphone manufacturers follow different pricing strategies.
- Manually collecting smartphone information from websites requires significant effort.
- Identifying smartphone pricing patterns and specifications requires proper data analysis.

**Solution:**

This project uses Python and Web Scraping to collect smartphone information from Flipkart and applies Exploratory Data Analysis and statistical techniques to understand pricing patterns and relationships between smartphone specifications.

---

## 🎯 3. Project Objectives

1. Collect smartphone data from Flipkart using Python and Selenium.
2. Extract important information such as brand, model, RAM, storage and price.
3. Collect smartphone specifications, including display, processor, battery and warranty.
4. Handle missing values and inconsistent data.
5. Perform data cleaning and preprocessing.
6. Analyze smartphone prices across different brands.
7. Understand the distribution of smartphone prices.
8. Identify potential outliers in numerical columns.
9. Explore relationships between RAM, storage, battery and price.
10. Perform One-Way ANOVA hypothesis testing.
11. Generate meaningful business insights and recommendations.

---

## 🛠️ 4. Technologies and Libraries Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Selenium | Automated web scraping |
| Chrome WebDriver | Browser automation |
| Regular Expressions (Regex) | Extracting specific information from text |
| Pandas | Data cleaning and data manipulation |
| NumPy | Numerical operations and missing-value handling |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| SciPy | Statistical hypothesis testing |
| Jupyter Notebook | Writing and executing Python code |
| VS Code | Development environment |
| Git & GitHub | Version control and project hosting |

### Why These Technologies?

- **Python:** Provides a flexible environment for collecting, processing and analyzing data.
- **Selenium:** Automates browser activities and collects smartphone information from web pages.
- **Pandas:** Organizes raw information into DataFrames and supports data cleaning.
- **NumPy:** Supports numerical calculations and data processing.
- **Matplotlib and Seaborn:** Help identify patterns through statistical charts.
- **SciPy:** Provides statistical tests to evaluate differences between groups.

---

## 📂 5. Dataset Description

**Data Source:** Flipkart

**Search Keyword:** Smart mobiles

**Data Collection Method:** Automated Web Scraping

**Dataset Name:** Indian Smartphone Price Analysis

The dataset contains information about different smartphone brands, models, prices and technical specifications.

### Dataset Information

- Total Records in Cleaned Dataset: 984
- Total Columns: 10

### Dataset Columns

| Column Name | Description |
|---|---|
| Brand | Name of the smartphone manufacturer |
| Model | Name of the smartphone model |
| RAM | Random Access Memory capacity in GB |
| Color | Available smartphone colour |
| Storage | Internal storage capacity in GB |
| Price | Current selling price collected from the listing |
| Display | Smartphone display specifications |
| Processor | Processor or chipset information |
| Warranty | Manufacturer warranty information |
| Battery | Battery capacity measured in mAh |

**Note:** The dataset represents the collected product information at the time of scraping. Prices and product availability may change over time.

---

# 🔄 6. Project Workflow

The project follows the below data analytics workflow.

### Step 1: Data Collection

- Opened Flipkart using Selenium.
- Searched for smartphones using the keyword `Smart mobiles`.
- Navigated through multiple search result pages.
- Collected smartphone product information.

**Why is it important?**

Automated data collection reduces manual effort and helps gather structured information from multiple product listings.

### Step 2: Web Scraping

Used Selenium and different extraction techniques to collect smartphone details.

**Techniques Used:**

- XPath (`By.XPATH`) – Locate the search box.
- CSS Selectors (`By.CSS_SELECTOR`) – Identify smartphone product details.
- Regex (`re.findall()` and `re.search()`) – Extract specific information.
- Text Extraction (`.text`) – Collect visible product information.
- Python Lists – Store extracted information.

**Why is it important?**

Web scraping helps collect large amounts of product information efficiently and prepares the data for further analysis.

### Step 3: DataFrame Creation

The extracted information is stored in Python lists and combined into a Pandas DataFrame.

```python
df = pd.DataFrame({
    'Brand': BRAND,
    'Model': MODEL,
    'RAM': RAM,
    'Color': COLOR,
    'Storage': STORAGE,
    'Price': PRICE,
    'Display': DISPLAY,
    'Processor': PROCESSOR,
    'Warranty': WARRANTY,
    'Battery': BATTERY
})
```

**Why is it important?**

A DataFrame organizes collected information into rows and columns, making it easier to clean, filter and analyze.

### Step 4: Data Cleaning and Preprocessing

Performed the following operations:

- Checked dataset dimensions.
- Identified numerical and categorical columns.
- Checked missing values.
- Handled missing values using Mode and Median imputation.
- Converted numerical columns into appropriate data types.
- Removed commas from price values.
- Standardized text columns.
- Verified missing values after cleaning.

**Why is it important?**

Data cleaning improves data quality and ensures that calculations, statistical analysis and visualizations produce meaningful results.

### Step 5: Exploratory Data Analysis

Performed:

- Univariate Analysis.
- Bivariate Analysis.
- Multivariate Analysis.
- Numerical Analysis.
- Categorical Analysis.

**Why is it important?**

EDA helps understand data distributions, discover patterns, identify unusual values and explore relationships between different features.

### Step 6: Hypothesis Testing

Applied One-Way ANOVA to investigate whether average smartphone prices differ across RAM, processor and brand groups.

**Why is it important?**

Hypothesis testing helps determine whether observed differences between groups are statistically significant.

### Step 7: Business Insights

Analyzed the results to identify smartphone pricing patterns and provide useful recommendations.

**Why is it important?**

Business insights help convert analytical results into meaningful information that can support better decisions.

---

# 🕸️ 7. Web Scraping Process

### Data Source

- Website: Flipkart
- Search Keyword: Smart mobiles
- Method: Automated Web Scraping
- Browser: Google Chrome
- Automation Tool: Selenium

### Web Scraping Steps

**1. Open Flipkart Website**

Used Selenium WebDriver to open the Flipkart website.

**2. Search Smartphones**

Located the search box using XPath and entered the search keyword.

**3. Navigate Multiple Pages**

Collected smartphone information from multiple search result pages.

**4. Extract Product Details**

Used CSS Selectors and XPath to locate product information.

**5. Extract Required Information**

Used Regular Expressions to extract:

- Brand
- Model
- RAM
- Color
- Storage
- Price
- Display
- Processor
- Warranty
- Battery

**6. Store Data**

Stored the extracted information in Python lists.

**7. Create DataFrame**

Combined the extracted lists into a Pandas DataFrame.

**8. Export Dataset**

Saved the collected information into a CSV file.

### Python Libraries Used for Web Scraping

```python
import pandas as pd
import numpy as np
import re

from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.chrome.service import Service
from selenium.webdriver.chrome.options import Options

from webdriver_manager.chrome import ChromeDriverManager
```

**Why Web Scraping?**

Web scraping makes it possible to collect structured product information automatically instead of manually visiting individual product pages.

---

# 🧹 8. Data Cleaning and Preprocessing

Data cleaning is an important stage because raw web-scraped data may contain missing values, inconsistent formats and incorrect data types.

### 8.1 Data Inspection

Used the following Pandas functions:

| Function | Purpose |
|---|---|
| `df.shape` | Check rows and columns |
| `df.info()` | Understand dataset information |
| `df.dtypes` | Check column data types |
| `df.describe()` | Generate statistical summaries |
| `df.isnull().sum()` | Identify missing values |

### 8.2 Handling Missing Values

Applied different imputation methods.

| Column | Missing Value Treatment |
|---|---|
| Color | Mode |
| Warranty | Mode |
| Display | Mode |
| Processor | Brand-based placeholder |
| Model | Brand-based unknown label |
| RAM | Median |
| Storage | Median |
| Battery | Median |

### 8.3 Data Type Conversion

Converted columns into suitable data types.

**Categorical Columns:**
- Brand
- Model
- Color
- Display
- Processor
- Warranty

**Numerical Columns:**
- RAM
- Storage
- Price
- Battery

Example:

```python
df['Price'] = pd.to_numeric(
    df['Price'].astype(str).str.replace(',', ''),
    errors='coerce'
)
```

### 8.4 Missing Value Verification

After handling missing values, checked the dataset again using:

```python
df.isnull().sum()
```

**Why Data Cleaning Is Important:**

- Improves data quality.
- Handles incomplete records.
- Ensures correct numerical calculations.
- Reduces errors during statistical analysis.
- Makes the dataset suitable for visualization.

**Note:** Imputed values and placeholders are not verified product specifications. They should be distinguished from values directly collected from listings when interpreting results.

---

# 📊 9. Exploratory Data Analysis (EDA)

Exploratory Data Analysis is used to understand the dataset and identify patterns, distributions and relationships between variables.

The project performs three major types of analysis.

## A. Univariate Analysis – Numerical Data

Univariate analysis examines one numerical variable at a time.

### 1. Histogram – Smartphone Price Distribution

**Question:** What is the distribution of smartphone prices?

**What the chart shows:**

- Distribution of smartphone selling prices.
- Frequency of smartphones across different price ranges.
- Concentration of products in different price segments.

**Observation:**

- Most smartphones are available in lower and medium price ranges.
- Only a few smartphones have very high prices.
- The distribution is right-skewed.
- The reported average smartphone price is approximately ₹31,519.

**Why is it important?**

It helps understand the overall pricing pattern and identify popular price ranges.

### 2. Box Plot – RAM Distribution

**Question:** What is the distribution of smartphone RAM?

**What the chart shows:**

- Minimum and maximum values.
- Median RAM.
- Interquartile range.
- Potential outliers.

**Observation:**

- Most smartphones have RAM between 4 GB and 8 GB.
- The reported median RAM is 6 GB.
- One higher-RAM outlier is identified at 16 GB.

**Why is it important?**

It helps understand the distribution of RAM and identify unusual configurations.

### 3. Box Plot – Numerical Outlier Analysis

Analyzed potential outliers in:

- Price
- RAM
- Storage
- Battery

Used the Interquartile Range (IQR) method.

\[
IQR = Q3 - Q1
\]

\[
Lower\ Bound = Q1 - 1.5(IQR)
\]

\[
Upper\ Bound = Q3 + 1.5(IQR)
\]

**Why is it important?**

Outlier analysis helps identify unusual values that may influence statistical calculations and business interpretations.

## B. Univariate Analysis – Categorical Data

Categorical analysis examines the frequency of different categories.

### Pie Chart Analysis

Analyzed:

1. Top 5 Smartphone Brands.
2. Top 5 Smartphone Models.
3. Top 5 Smartphone Colors.
4. Top 5 Display Types.
5. Top 5 Smartphone Processors.
6. Top 5 Warranty Types.

**Key Observation:**

The project report identifies the following distribution among the five brands shown:

| Brand | Share |
|---|---:|
| Samsung | 29.8% |
| Realme | 20.4% |
| POCO | 20.2% |
| Motorola | 15.4% |
| Vivo | 14.2% |

**Why is it important?**

It helps understand which brands and product categories appear most frequently in the collected dataset.

## C. Bivariate Analysis – Numerical vs Numerical

### 1. Scatter Plot – RAM vs Smartphone Price

**Question:** What is the relationship between RAM and smartphone price?

**What the chart shows:**

- RAM capacity on the X-axis.
- Smartphone selling price on the Y-axis.
- Individual smartphone records as data points.

**Observation:**

- Smartphones with higher RAM generally have higher prices.
- 6 GB, 8 GB and 12 GB RAM phones are available across different price ranges.
- Some 12 GB and 16 GB RAM smartphones have very high prices.

**Why is it important?**

It helps explore how RAM capacity is associated with smartphone pricing.

### 2. Scatter Plot – Battery vs Smartphone Price

**Question:** What is the relationship between battery capacity and smartphone price?

**What the chart shows:**

- Battery capacity on the X-axis.
- Smartphone price on the Y-axis.

**Why is it important?**

It helps examine whether battery capacity is associated with differences in smartphone prices.

## D. Bivariate Analysis – Numerical vs Categorical

### Line Plot – Processor vs Average Smartphone Price

**Question:** Which processor has the highest average price?

**What the chart shows:**

- Processor categories.
- Average selling price for each processor.
- Comparison of processor-wise pricing.

**Observation:**

- Snapdragon 8 has the highest average selling price in the processor groups highlighted in the report.
- Apple Processor and Exynos 2500 also have higher average prices.
- Tensor G4 has the lowest average selling price among the top 10 processors shown.

**Why is it important?**

It helps understand pricing differences between smartphone processor categories.

## E. Multivariate Analysis – Correlation Heatmap

### Correlation Analysis

**Question:** What is the relationship between RAM, Storage, Price and Battery?

**What the chart shows:**

- Correlation between numerical features.
- Positive and negative relationships.
- Strength of relationships between variables.

### Correlation Results

| Feature Relationship | Correlation |
|---|---:|
| Storage vs Price | +0.71 |
| RAM vs Price | +0.56 |
| Battery vs Price | +0.033 |
| RAM vs Storage | +0.72 |

**Observations:**

- Storage and Price show a strong positive correlation.
- RAM and Price show a moderate positive correlation.
- Battery and Price show a very weak positive correlation.
- RAM and Storage show a strong positive correlation.

**Why is it important?**

Correlation analysis helps understand how numerical smartphone specifications are associated with each other.

**Note:** Correlation does not establish a cause-and-effect relationship.

---

# 🧪 10. Hypothesis Testing – One-Way ANOVA

Hypothesis testing is used to evaluate whether average smartphone prices differ across different groups.

The project applies One-Way ANOVA using the SciPy library.

### Test 1: RAM vs Smartphone Price

**Question:** Does RAM capacity significantly affect smartphone prices?

**Null Hypothesis (H₀):**

Average smartphone prices are equal across different RAM groups.

**Alternative Hypothesis (H₁):**

At least one RAM group has a different average smartphone price.

**Statistical Test:** One-Way ANOVA

**Steps:**

1. Group smartphones based on RAM capacity.
2. Collect prices for each RAM group.
3. Apply One-Way ANOVA.
4. Calculate the F-statistic and P-value.
5. Compare the P-value with 0.05.

**Results:**

- F-statistic: 86.63195
- P-value: Approximately 4.58 × 10⁻⁸⁷

**Conclusion:**

Since the P-value is below 0.05, reject the null hypothesis.

There is statistical evidence that average smartphone prices differ across RAM groups.

### Test 2: Processor vs Smartphone Price

**Question:** Does the processor significantly affect smartphone prices?

**Null Hypothesis (H₀):**

Average smartphone prices are equal across different processor groups.

**Alternative Hypothesis (H₁):**

At least one processor group has a different average smartphone price.

**Statistical Test:** One-Way ANOVA

**Steps:**

1. Group smartphones based on processor type.
2. Collect prices for each processor group.
3. Apply One-Way ANOVA.
4. Calculate the F-statistic and P-value.
5. Compare the P-value with 0.05.

**Results:**

- F-statistic: 75.31906
- P-value: Displayed as 0.0 by the notebook.

**Conclusion:**

Since the P-value is below 0.05, reject the null hypothesis.

There is statistical evidence that average smartphone prices differ across processor groups.

### Test 3: Brand vs Smartphone Price

**Question:** Do average smartphone prices differ across brands?

**Null Hypothesis (H₀):**

Average smartphone prices are equal across different brand groups.

**Alternative Hypothesis (H₁):**

At least one brand group has a different average smartphone price.

**Statistical Test:** One-Way ANOVA

**Steps:**

1. Group smartphones based on brand.
2. Collect prices for each brand.
3. Apply One-Way ANOVA.
4. Calculate the F-statistic and P-value.
5. Compare the P-value with 0.05.

**Results:**

- F-statistic: 27.48931
- P-value: Approximately 3.80 × 10⁻¹⁰⁰

**Conclusion:**

Since the P-value is below 0.05, reject the null hypothesis.

There is statistical evidence that average smartphone prices differ across brand groups.

### Overall Hypothesis Testing Conclusion

The three ANOVA tests indicate statistically significant differences in average smartphone prices across RAM, processor and brand groups.

**Why is Hypothesis Testing Important?**

- Helps evaluate differences between groups.
- Supports data-driven conclusions.
- Provides statistical evidence.
- Reduces dependence on visual observations alone.

**Statistical Note:** ANOVA does not identify exactly which pairs of groups differ. Post-hoc tests are needed for pairwise comparisons. Results also depend on the assumptions of the test and do not establish causation.

---

# 💡 11. Key Insights and Observations

Based on the collected dataset and project analysis:

1. The reported average smartphone price is approximately ₹31,519.
2. Most smartphone listings are concentrated in lower and medium price ranges.
3. Most smartphones have RAM capacities between 4 GB and 8 GB.
4. Storage has a positive relationship with smartphone price.
5. RAM has a moderate positive relationship with smartphone price.
6. Battery capacity has a very weak relationship with smartphone price.
7. Different smartphone brands have different average selling prices.
8. Processor categories show differences in average smartphone prices.
9. The ANOVA results indicate statistically significant price differences across the tested groups.

These observations describe the collected dataset and should not be generalized to the entire Indian smartphone market.

---

# 📌 12. Business Recommendations

Based on the analysis, the following recommendations can be made:

1. Customers should compare smartphone prices across different brands before purchasing.
2. Buyers should consider RAM, storage and processor specifications when selecting smartphones.
3. Companies should monitor competitor pricing.
4. Manufacturers should focus on customer requirements.
5. Analysts should regularly update smartphone datasets.
6. Customers should compare features and prices to identify value-for-money smartphones.
7. Businesses can use statistical analysis to understand differences between smartphone product categories.

---

# 🚀 13. Future Enhancements

This project can be further improved by adding the following features:

### 1. Real-Time Smartphone Price Tracking

Collect updated smartphone prices regularly to understand price changes over time.

### 2. Machine Learning Price Prediction

Develop a machine learning model to estimate smartphone prices using RAM, storage, processor and other specifications.

### 3. Advanced Data Analysis

Perform additional statistical tests and investigate individual brand and specification differences.

### 4. Multiple Website Data Collection

Collect smartphone information from different e-commerce websites and compare their prices.

### 5. Historical Price Analysis

Maintain historical datasets to identify price changes and market trends over time.

### 6. Automated Data Collection

Schedule web scraping to collect updated product information at regular intervals.

### Real-World Applications

**For Customers:**
- Compare smartphone specifications.
- Understand price differences.
- Identify suitable smartphones within a budget.

**For Retailers:**
- Understand competitor pricing.
- Analyze product categories.
- Study brand-wise price differences.

**For Data Analysts:**
- Perform exploratory data analysis.
- Identify pricing patterns.
- Conduct statistical testing.
- Generate meaningful business insights.

---

# 📁 14. Project Folder Structure

```text
Indian-Smartphone-Price-Analysis/
│
├── Case Study on Indian Smartphone Price Analysis.ipynb
│
├── Indian_Smartphone_Price_Analysis.csv
│
├── Indian_Smartphone_Price_Analysis_Cleaned.csv
│
├── README.md
│
└── requirements.txt
```

### File Description

| File | Description |
|---|---|
| Jupyter Notebook | Complete Python code for web scraping, data cleaning, EDA and hypothesis testing |
| Raw CSV | Original collected smartphone dataset |
| Cleaned CSV | Preprocessed smartphone dataset |
| README.md | Project documentation |
| requirements.txt | Required Python libraries |

---

# ⚙️ 15. Installation and Execution

Follow these steps to run the project on your local system.

### Step 1: Install Python

Download Python from:

https://www.python.org/downloads/

Check Python installation:

```bash
python --version
```

### Step 2: Clone the GitHub Repository

```bash
git clone https://github.com/vedavedyaram/Indian-Smartphone-Price-Analysis.git
```

### Step 3: Navigate to the Project Folder

```bash
cd Indian-Smartphone-Price-Analysis
```

### Step 4: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 5: Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Mac/Linux:**

```bash
source venv/bin/activate
```

### Step 6: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 7: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 8: Open the Project Notebook

Open:

`Case Study on Indian Smartphone Price Analysis.ipynb`

### Step 9: Execute the Code

Run the notebook cells in sequence to perform:

1. Data collection.
2. Web scraping.
3. DataFrame creation.
4. Data cleaning.
5. Exploratory Data Analysis.
6. Data visualization.
7. Hypothesis testing.
8. Exporting the cleaned dataset.

**Important:** The web scraping section requires Google Chrome and a compatible Chrome WebDriver. Website structure and access restrictions can change, so scraping code may require updates. Follow the website's applicable terms and usage restrictions.

---

# 📦 16. Requirements

Create a `requirements.txt` file with the following libraries:

```text
pandas
numpy
selenium
webdriver-manager
matplotlib
seaborn
scipy
jupyter
```

Install all dependencies using:

```bash
pip install -r requirements.txt
```

---

# ⚠️ 17. Project Limitations

- The dataset represents a particular collection period and does not contain guaranteed live prices.
- Website HTML structures and CSS selectors may change.
- Some missing values are handled using statistical imputation or placeholder labels.
- Correlation does not establish causation.
- ANOVA does not identify which individual groups differ without additional testing.
- The collected data may contain incomplete or inconsistent product descriptions.
- The findings are based on the available dataset and should not be considered a complete representation of the Indian smartphone market.

---

# 👨‍💻 18. Author

**Mundru Veda Vedya Ram**

B.Tech – Computer Science and Engineering (Data Science)

**GitHub:**  
https://github.com/vedavedyaram

**LinkedIn:**  
https://www.linkedin.com/in/mvvram/

---

# ⭐ 19. Conclusion

The Indian Smartphone Price Analysis project demonstrates a complete data analytics workflow, starting from automated web scraping and data collection to data cleaning, exploratory data analysis, statistical visualization and hypothesis testing.

Through this project, smartphone information collected from Flipkart was transformed into a structured dataset and analyzed to understand pricing patterns, brand differences and relationships between smartphone specifications.

The project demonstrates practical knowledge of Python programming, Selenium, Pandas, NumPy, data visualization and statistical analysis.

It also highlights how data analytics can help transform raw information into meaningful insights for better purchasing decisions and business understanding.

**Turning Smartphone Data into Meaningful Insights!**

Thank you for visiting my project.

If you find this project useful, please consider giving it a ⭐ on GitHub.
