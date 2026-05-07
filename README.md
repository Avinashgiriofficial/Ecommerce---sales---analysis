# 🛒 E-commerce Sales & Customer Behavior Analysis

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat-square&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?style=flat-square&logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.x-11557c?style=flat-square)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-F7931E?style=flat-square&logo=scikit-learn)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

> A complete end-to-end data analysis project covering revenue trends, customer demographics, product performance, acquisition channels, discount strategy, and ML-based customer segmentation for a D2C e-commerce platform.

---

## 📊 Project Highlights

| Metric | Value |
|--------|-------|
| Total Revenue Analyzed | ₹2.06 Crore |
| Orders | 12,000 |
| Customers | 2,000 |
| Time Period | Jan 2023 – Dec 2024 |
| Charts Generated | 9 |
| ML Model | K-Means RFM Segmentation |

---

## 🗂️ Project Structure

```
ecommerce-sales-analysis/
│
├── 📁 data/
│   ├── customers.csv          ← Customer profiles (2,000 rows)
│   └── orders.csv             ← Order transactions (12,000 rows)
│
├── 📁 notebooks/
│   └── analysis.ipynb         ← Full interactive Jupyter notebook
│
├── 📁 outputs/
│   ├── 01_monthly_revenue_trend.png
│   ├── 02_category_performance.png
│   ├── 03_customer_demographics.png
│   ├── 04_channel_analysis.png
│   ├── 05_payment_delivery.png
│   ├── 06_category_quarter_heatmap.png
│   ├── 07_discount_impact.png
│   ├── 08_customer_segmentation.png
│   └── 09_kpi_dashboard.png
│
├── 📁 src/
│   ├── generate_data.py       ← Synthetic dataset generator
│   └── analysis.py            ← Script-based full analysis pipeline
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 🔍 Analysis Breakdown

### 1. 📈 Revenue Trend Analysis
- Month-over-month revenue with 3-month rolling average
- Dual-axis chart overlaying order volume
- Seasonal pattern identification (Q4 festive season peaks)

### 2. 🛍️ Category Performance
- Revenue, average order value, and return rate by product category
- Identified top and underperforming categories
- Color-coded return rate alert system

### 3. 👥 Customer Demographics
- Revenue split by gender, age group, and city
- Top 8 city revenue ranking
- 25–34 age group identified as primary buyer segment

### 4. 📣 Acquisition Channel ROI
- Revenue and order volume by channel (Organic, Paid, Social, Email, etc.)
- Return rate analysis per channel to measure quality of traffic
- Identified Organic Search as the highest-value channel

### 5. 💳 Payment & Delivery Insights
- Revenue share by payment method (UPI, Credit Card, COD, etc.)
- Correlation between delivery speed and customer ratings
- UPI dominates at 38% of transactions

### 6. 🌡️ Category × Quarter Heatmap
- Cross-tab of category revenue across all quarters
- Identifies seasonal buying trends per category

### 7. 🏷️ Discount Impact Analysis
- Revenue distribution across discount tiers (0% → 25%)
- Bubble chart: avg order value vs discount vs return rate
- Finding: High discounts (>20%) increase return rate by ~2%

### 8. 🔍 RFM Customer Segmentation (K-Means)
- **R**ecency · **F**requency · **M**onetary value calculation
- K-Means clustering into 4 meaningful segments:
  - 🏆 **Champions** — high value, frequent, recent buyers
  - ✨ **Recent Buyers** — newly acquired, promising
  - ⚠️ **At Risk** — once loyal, now inactive
  - 😴 **Lost** — low value, long inactive
- Scatter plot + segment size vs average LTV bar chart

### 9. 📊 KPI Dashboard
- 8-card executive summary: Revenue, Orders, Customers, AOV, Return Rate, Rating, Repeat Rate, Top Category

---

## 💡 Key Business Insights

1. **Skin Care** is the highest revenue category — prioritize inventory and marketing
2. **Organic Search** delivers the most revenue — invest in SEO content
3. **25–34 age group** are the primary buyers — tailor messaging for millennials
4. **Mumbai & Delhi** top markets — run city-specific promotions
5. **Return rate > 12%** for some categories — improve product descriptions
6. **Cap discounts at 15%** to avoid quality perception issues and reduce returns
7. **UPI is dominant** — ensure seamless UPI experience and offer cashback
8. **At Risk & Lost segments** need re-engagement campaigns with personalized offers

---

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- pip

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/ecommerce-sales-analysis.git
cd ecommerce-sales-analysis

# Install dependencies
pip install -r requirements.txt

# Generate the dataset
python src/generate_data.py

# Run full analysis (saves all charts to /outputs)
python src/analysis.py

# OR open the Jupyter notebook
jupyter notebook notebooks/analysis.ipynb
```

---

## 📦 Dependencies

```
pandas>=2.0.0
numpy>=1.24.0
matplotlib>=3.7.0
seaborn>=0.12.0
scikit-learn>=1.3.0
nbformat>=5.7.0
jupyter>=1.0.0
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **Python** | Core language |
| **Pandas** | Data manipulation & aggregation |
| **NumPy** | Numerical operations |
| **Matplotlib** | Custom data visualizations |
| **Seaborn** | Statistical heatmaps |
| **Scikit-learn** | K-Means clustering, StandardScaler |
| **Jupyter** | Interactive notebook environment |

---

## 📸 Sample Charts

> All charts are saved to the `/outputs` folder after running the analysis.

| Chart | Description |
|-------|------------|
| `01_monthly_revenue_trend.png` | Revenue + orders over 24 months |
| `02_category_performance.png` | Category revenue, AOV & returns |
| `03_customer_demographics.png` | Gender, age, city breakdown |
| `06_category_quarter_heatmap.png` | Seasonal revenue heatmap |
| `08_customer_segmentation.png` | RFM K-Means cluster plot |
| `09_kpi_dashboard.png` | Executive KPI summary |

---

## 📄 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

## 👤 Author

**Avinash Giri**  
Finance & Data Analytics | BA Finance Graduate  
📧 [avinashgiri363@gmail.com](mailto:avinashgiri363@gmail.com)  
🔗 [LinkedIn](https://www.linkedin.com/in/avinash-giri-229162295) · [GitHub](https://github.com/Avinashgiriofficial)

---

*If you found this project useful, please ⭐ star the repository!*
