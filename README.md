# Zippto Night Owl – Business & Profitability Analysis

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## Project Overview

Zippto is a quick-commerce grocery delivery platform that
introduced midnight delivery services across four Indian cities.

This project evaluates the financial sustainability of midnight
delivery, customer purchasing behaviour, operational performance
and the effectiveness of a free-delivery experiment.

## Interactive Tableau Dashboard

[View Live Dashboard](https://public.tableau.com/views/ZipptoNightOwlAnalysis_17981746988290/ExecutiveOverview)

[📊 View Dashboard Screenshots](dashboards/)

The interactive dashboard consists of three analytical views:

- **Executive Overview** – Order trends, revenue, night order
  share and delivery performance.
- **Profitability Analysis** – Contribution margins, operating
  costs and city-level profitability.
- **Customer Behaviour & A/B Testing** – Repeat purchases,
  free-delivery experiments and their financial impact.

## Business Problem

The CFO expressed concerns regarding the financial losses
associated with midnight delivery, while the Growth team
believed the service encouraged repeat purchasing and
long-term customer engagement.

This analysis evaluates both perspectives using transactional
data, operational costs and experimental results.

## Project Objectives

- Clean and validate transactional data.
- Analyse daytime and nighttime purchasing behaviour.
- Evaluate delivery performance and refund rates.
- Calculate contribution margins and operational costs.
- Identify city-level profitability challenges.
- Evaluate free-delivery effectiveness through A/B testing.
- Provide actionable business recommendations.

## Tools and Technologies

| Technology | Purpose |
|---|---|
| Python | Data processing and analysis |
| Pandas | Data cleaning and transformation |
| NumPy | Numerical calculations |
| Jupyter Notebook | Analysis and documentation |
| Tableau Public | Interactive dashboards and data visualization |
| GitHub | Version control and project documentation |

## Dataset Overview

| Parameter | Details |
|---|---|
| Raw transaction records | 340,249 |
| Analysis period | 16 weeks |
| Customers | 42,000 |
| Cities | 4 |
| Stores | 28 |
| Riders | 240 |
| Night-enabled stores | 16 |
| Experiment duration | 8 weeks |
| Currency | INR |

## Data Cleaning and Preprocessing

- Missing value assessment
- Duplicate transaction removal
- City name standardization
- UTC to IST timestamp conversion
- Test order removal
- Refund reconciliation
- Data validation and consistency checks
- Feature engineering

## Key Business Findings

| Performance Metric | Result |
|---|---:|
| Cleaned delivered orders | 316,981 |
| Night order share | 16.89% |
| Night repeat rate | 85.72% |
| Day contribution per order | ₹97.17 |
| Night contribution per order | -₹21.52 |
| Free-delivery order lift | 14.85% |
| Lowest night contribution per order | Hyderabad |

## A/B Testing Results

The experiment evaluated the impact of free delivery on
nighttime ordering behaviour.

| Metric | Control | Free Delivery |
|---|---:|---:|
| Night orders per assigned user | 0.6501 | 0.7467 |
| Contribution per assigned user before fixed costs | ₹40.30 | ₹27.82 |

Free delivery increased order frequency but reduced nighttime
contribution per assigned customer by approximately 31%.

## Business Recommendations

- Evaluate minimum basket values for free delivery.
- Test targeted promotional strategies.
- Optimize nighttime store operations.
- Investigate higher nighttime refund rates.
- Monitor customer retention after promotional incentives end.
- Evaluate city-specific break-even targets.

## How to Run the Project

### 1. Download the dataset

[Download Zippto Night Owl Dataset](https://d2ufls9ug2ki79.cloudfront.net/uploaded/1797833337810-zippto_night_owl_v1.1.zip)

### 2. Prepare the project directory

Extract the downloaded CSV and JSON files into a folder
named `data` alongside the Jupyter Notebook.

### 3. Install dependencies

```bash
pip install pandas numpy notebook
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the analysis notebook and execute all cells sequentially.

##Final Report

[VIEW_Zippto_Analysis_Finalreport](https://drive.google.com/file/d/1Uxpesq8V30EzhpcmIwiXASyh23JSl0kd/view?usp=sharing)

## Conclusion

Midnight delivery demonstrates substantial recurring demand.
However, current operating costs and promotional expenses
present profitability challenges.

The findings support testing targeted incentives and improving
operational efficiency to achieve sustainable growth.

## Author

**Hari Niranjan S**

B.Tech in Computer Science and Engineering  
Data Analytics | Python | SQL | Power BI

---

This project was developed as part of the India AI Open
Data Analyst (Gen AI) Build challenge.
