# Manufacturing Productivity and Downtime Analysis

## Project Overview

This project investigates manufacturing productivity, production efficiency, and downtime factors using statistical analysis and data visualization.

The objective is to identify the major contributors to production delays, examine operator and product performance, and provide data-driven recommendations to improve manufacturing operations.

The analysis uses manufacturing production and downtime records to explore operational patterns and evaluate whether differences in performance across operators and products are statistically significant.

## Project Objectives

- Analyse overall production time and production efficiency.
- Investigate excess production time and downtime patterns.
- Evaluate operator-wise production performance.
- Identify the most frequent and time-consuming downtime factors.
- Examine production performance across different products, sizes, and flavours.
- Perform statistical hypothesis testing to assess differences between groups.
- Provide actionable recommendations to improve productivity.

## Tools and Technologies

- **Python** – Data analysis and statistical computing
- **Pandas** – Data manipulation and preparation
- **NumPy** – Numerical computations
- **SciPy** – Statistical hypothesis testing
- **Statsmodels** – Statistical analysis
- **Matplotlib & Seaborn** – Data visualization
- **Jupyter Notebook** – Analysis and documentation

## Dataset Description

The project uses four source tables:

1. Line Productivity
2. Products
3. Line Downtime
4. Downtime Factors

The datasets were cleaned, transformed, and merged to create an analytical dataset.

The final analysis contains **38 unique production batches**.

Additional variables were created, including:

- Actual Batch Duration
- Excess Production Time
- Production Efficiency
- Total Downtime
- Downtime Percentage

## Methodology

### 1. Data Cleaning and Preparation
- Imported and examined the four source datasets.
- Checked data types, missing values, and duplicate batch records.
- Restructured downtime records into a suitable analytical format.
- Merged the datasets.
- Corrected production duration for a batch crossing midnight.
- Created additional performance metrics.

### 2. Exploratory Data Analysis
- Calculated descriptive statistics.
- Examined production time distributions.
- Analysed downtime frequency and duration.
- Compared production efficiency across operators and products.
- Created visualizations to communicate findings.

### 3. Statistical Analysis

The following statistical methods were applied:

- Shapiro-Wilk test for normality assessment.
- Levene's test for homogeneity of variance.
- One-way ANOVA for comparing operator production efficiency.
- Kruskal-Wallis test for comparing operator excess production time and product efficiency.

## Key Findings

### Overall Production Performance

| Metric | Result |
|---|---:|
| Number of batches | 38 |
| Average production duration | 101.53 minutes |
| Median production duration | 100 minutes |
| Minimum duration | 60 minutes |
| Maximum duration | 205 minutes |
| Standard deviation | 29.98 minutes |
| Total downtime | 1,388 minutes |
| Average downtime per batch | 36.53 minutes |

### Downtime Analysis

The three largest contributors to downtime were:

| Downtime Factor | Downtime (minutes) |
|---|---:|
| Machine Adjustment | 332 |
| Machine Failure | 254 |
| Inventory Shortage | 225 |

These three factors accounted for approximately **58.43% of total recorded downtime**.

### Operator Performance

Average production efficiency by operator:

| Operator | Average Efficiency |
|---|---:|
| Charlie | 70.97% |
| Dee | 66.81% |
| Dennis | 65.91% |
| Mac | 63.26% |

Statistical testing did not identify a significant difference in operator efficiency (ANOVA p-value = 0.741).

The Kruskal-Wallis test also did not identify a significant difference in excess production time across operators (p-value = 0.719).

### Product Performance

Average production efficiency by product:

| Product | Average Efficiency |
|---|---:|
| CO-2L | 66.12% |
| CO-600 | 67.34% |
| DC-600 | 71.67% |
| LE-600 | 71.00% |
| OR-600 | 44.44% |
| RB-600 | 64.45% |

The Kruskal-Wallis test indicated no statistically significant difference in production efficiency distributions across products (p-value = 0.623).

The OR-600 result should be interpreted cautiously because it was based on only one production batch.

## Visualizations

The project includes visualizations covering:

- Distribution of production time
- Production duration boxplot
- Downtime distribution across factors
- Downtime frequency across factors
- Operator-related versus non-operator-related downtime
- Downtime patterns across operators
- Production efficiency across products and flavours
- Average excess production time by product

All visualizations are available in the `Visualizations` folder.

## Recommendations

Based on the statistical findings, the following recommendations are proposed:

1. **Improve equipment reliability:** Investigate recurring machine adjustments and machine failures through preventive maintenance.
2. **Strengthen inventory management:** Improve material planning and replenishment to reduce inventory-related stoppages.
3. **Standardize production changeovers:** Introduce clear procedures and checklists for batch changes and coding activities.
4. **Monitor production performance:** Track production duration, downtime, and efficiency regularly.
5. **Expand data collection:** Collect more production observations to improve the reliability and statistical power of future comparisons.

## Project Structure

```text
Manufacturing-Productivity-Downtime-Analysis/
│
├── WEEK8_DATASCIENCE.ipynb
│
├── Cleaned_and_prepared_datasets/
│   ├── cleaned_batch_dataset.csv
│   └── cleaned_merged_dataset.csv
│
├── Visualizations/
│
├── Statistical_report.pdf
│
├── PRESENTATION.pptx
│
└── README.md
```

## Limitations

- The analysis is based on a relatively small sample of 38 production batches.
- Some product groups have limited observations.
- The results describe patterns in the available dataset and do not establish causation.
- Larger datasets are recommended for more reliable statistical comparisons.

## Conclusion

This project demonstrates the application of Python-based data analysis, exploratory data analysis, statistical hypothesis testing, and visualization to a manufacturing productivity problem.

The findings highlight machine adjustment, machine failure, and inventory shortage as the major contributors to recorded downtime.

Although statistically significant differences in operator and product efficiency were not detected, the analysis provides useful insights into production performance and opportunities for operational improvement.

---

**Project Category:** Data Science | Statistical Analysis | Manufacturing Analytics

**Author:** Nikhila K. S.