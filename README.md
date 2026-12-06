![Logistics Exploratory Data Analysis & Visualization](assets/project-banner-motion-v5.svg)

# Logistics Exploratory Data Analysis & Visualization

A YuvaIntern Week 3 analytics case study that profiles the cleaned DataCo logistics dataset and communicates operational patterns through statistical summaries and visualizations.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-2563EB?style=flat-square&logo=python&logoColor=white) ![Seaborn](https://img.shields.io/badge/Seaborn-0E7490?style=flat-square&logo=python&logoColor=white)

## Data profile

| Measure | Result |
|---|---:|
| Records | 180,519 |
| Columns | 45 |
| Missing cells | 0 |
| Exact duplicate rows | 0 |
| Late delivery records | 98,977 |
| Average actual / scheduled days | 3.50 / 2.93 |

> Record counts refer to dataset rows, not necessarily unique orders. Results are drawn from the committed project documentation.

## Visual analytics

| Delivery status | Shipping-mode performance |
|---|---|
| ![Delivery status](Week3_Logistics_EDA/outputs/figures/01_delivery_status_distribution.png) | ![Mode performance](Week3_Logistics_EDA/outputs/figures/04_shipping_mode_performance.png) |
| Monthly activity | Numerical relationships |
| ![Monthly order trend](Week3_Logistics_EDA/outputs/figures/05_monthly_order_trend.png) | ![Correlation heatmap](Week3_Logistics_EDA/outputs/figures/06_correlation_heatmap.png) |

[Explore all 10 visualizations](Week3_Logistics_EDA/outputs/figures/) · [Read the complete report](Week3_Logistics_EDA/Week3_Logistics_EDA_Report.docx)

## What I analyzed

- Dataset quality, descriptive statistics and distribution of shipping times.
- Delivery status, shipping-mode performance and delay indicators.
- Monthly trends, regional activity and product categories.
- Relationships between order quantity, sales and other numerical features.

## Repository guide

| Location | Purpose |
|---|---|
| [EDA script](Week3_Logistics_EDA/src/eda_analysis.py) | Reproducible analytical workflow |
| [Reports](Week3_Logistics_EDA/reports/) | Dataset profile, summary statistics and correlation results |
| [Figures](Week3_Logistics_EDA/outputs/figures/) | Generated charts |
| [Detailed project notes](Week3_Logistics_EDA/README.md) | Methodology and findings |

## Run locally

```bash
git clone https://github.com/sparshhkul/Logistic_EDA_-_visualization.git
cd Logistic_EDA_-_visualization/Week3_Logistics_EDA
python -m venv .venv
# Activate .venv (Windows: .venv\\Scripts\\activate; macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
python src/eda_analysis.py
```

Keep the cleaned data at `data/DataCo_Logistics_Cleaned.csv`.

## Interpretation

EDA is useful for prioritizing questions, identifying unexpected patterns and informing feature selection. It does not establish causation; the findings should be validated before operational decisions.

## Related work

[Logistics intelligence](https://github.com/sparshhkul/Logistics_Analysis) · [Predictive logistics](https://github.com/sparshhkul/Logistics_data_Predictive_Optimization)

---

**Sparsh Kulshrestha** · MCA · Applied data & AI

[GitHub profile](https://github.com/sparshhkul) · [LinkedIn](https://www.linkedin.com/in/sparsh-kulshrestha-95555124a)
