# Social Media Impact on Students' Life | Exploratory Data Analysis

## Project Overview

This project explores the relationship between social media usage and different aspects of students' lives, including mental health, sleep patterns, perceived stress, and academic performance.

Using Python and exploratory data analysis (EDA), the project investigates usage patterns, identifies potential relationships between variables, and visualizes behavioral trends within the dataset.

The main objective is to understand how social media usage patterns are associated with students' well-being and academic performance.

## Objectives

- Analyze daily social media usage patterns.
- Explore the relationship between social media usage and sleep duration.
- Investigate mental health index distributions across different sleep groups.
- Examine perceived stress levels across social media usage categories.
- Explore the relationship between stress levels and academic performance.
- Analyze social media platform popularity and device preferences.
- Investigate late-night social media usage across gender and age groups.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Interactive analysis |

## Project Workflow

### 1. Data Loading
- Importing the dataset using Pandas.
- Initial inspection of the dataset.

### 2. Exploratory Data Analysis (EDA)
- Examining data types and dataset dimensions.
- Generating descriptive statistics.
- Reviewing sample records.
- Identifying missing values and empty strings.

### 3. Data Cleaning
- Analyzing missing values and their percentages.
- Preserving zero values where they represent valid observations.
- Removing records with missing values in `Perceived_Stress_Score` and `Academic_Performance_GPA`.

### 4. Data Analysis & Visualization

The following analyses are performed:

**Social Media Usage**
- Distribution of daily social media usage.
- Popularity of social media platforms.
- Device preferences among students.
- Late-night usage patterns by gender and age.

**Mental Health & Sleep**
- Correlation analysis between numerical variables.
- Relationship between daily usage hours and sleep duration.
- Mental health index across sleep duration groups.
- Mental health categorization based on index scores.

**Stress & Academic Performance**
- Average perceived stress across daily usage groups.
- Academic GPA across different stress levels.
- Relationship between sleep duration and academic performance.

## Key Analytical Variables

| Variable | Description |
|---|---|
| Daily_Usage_Hours | Daily social media usage |
| Weekend_Extra_Hours | Additional usage during weekends |
| Sleep_Duration_Hours | Daily sleep duration |
| Sleep_Quality_Score | Sleep quality score |
| Perceived_Stress_Score | Perceived stress level |
| Mental_Health_Index | Mental health index |
| Academic_Performance_GPA | Academic performance |
| Primary_Platform | Most frequently used social media platform |
| Late_Night_Usage | Late-night social media usage |
| Device_Type | Device used for social media |

## Repository Structure

```text
Social-Media-Impact-Analysis/
│
├── Data Analysis.ipynb
├── Social_media_impact_on_life.csv
└── README.md
```

*Note: The dataset is not necessarily included in this repository. Add it only if redistribution is permitted.*

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `Data Analysis.ipynb`.

5. Update the dataset file path in the notebook to match your local environment.

## Project Scope & Limitations

This project focuses on exploratory data analysis and descriptive statistical relationships.

The observed correlations should not be interpreted as evidence of causation. The analysis does not establish that social media usage directly causes changes in mental health, sleep quality, stress, or academic performance.

## Author

**Nader**

Aspiring Data Analyst | Python | SQL | Power BI

