# 🎯 Customer Segmentation using K-Means Clustering

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.3.0-orange)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Complete-success)

**An end-to-end machine learning project for customer segmentation using unsupervised learning**

[Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [Methodology](#-methodology) • [Results](#-results)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Business Problem](#-business-problem)
- [Features](#-features)
- [Installation](#-installation)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Methodology](#-methodology)
- [Results](#-results)
- [Visualizations](#-visualizations)
- [Key Findings](#-key-findings)
- [Technologies Used](#-technologies-used)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)
- [Acknowledgments](#-acknowledgments)

---

## 🌟 Overview

This project demonstrates a complete **customer segmentation analysis** using K-Means clustering on synthetic transaction data. It helps businesses identify distinct customer groups based on purchasing behavior, enabling targeted marketing strategies and revenue optimization.

The analysis uses **RFM (Recency, Frequency, Monetary)** framework combined with engagement metrics to segment customers into actionable groups.

---

## 💼 Business Problem

Understanding customer behavior is critical for:

- 🎯 **Targeted Marketing**: Tailor campaigns to specific customer segments
- 🔄 **Churn Prevention**: Identify at-risk customers for retention initiatives  
- 💰 **Revenue Optimization**: Focus resources on high-value segments
- 🎨 **Personalization**: Customize experiences based on segment characteristics
- 📊 **Resource Allocation**: Prioritize marketing spend based on segment potential

This project provides an automated, data-driven approach to customer segmentation with clear business interpretations and revenue impact estimates.

---

## ✨ Features

### Technical Features
- ✅ **Synthetic Data Generation**: Realistic transaction data using statistical distributions
- ✅ **RFM Analysis**: Recency, Frequency, Monetary feature engineering
- ✅ **Automated K Selection**: Elbow method + Silhouette score optimization
- ✅ **PCA Visualization**: 2D cluster visualization in principal component space
- ✅ **Reproducible**: Fixed random seed for consistent results
- ✅ **Well-Documented**: Comprehensive comments and markdown explanations

### Business Features
- 📊 **Automatic Cluster Interpretation**: Business-friendly segment naming
- 💰 **Revenue Uplift Estimation**: Quantified impact of targeted interventions
- 📈 **Multiple Visualizations**: 8+ charts for comprehensive analysis
- 📄 **CSV Exports**: Ready-to-use results for presentations
- 📋 **Executive Summary**: Actionable insights and recommendations

---

## 🚀 Installation

### Prerequisites
- Python 3.8 or higher
- Jupyter Notebook or JupyterLab
- pip package manager

### Setup

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/customer-segmentation.git
cd customer-segmentation
```

2. **Install required packages**
```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
```

Or use the requirements file:
```bash
pip install -r requirements.txt
```

3. **Launch Jupyter Notebook**
```bash
jupyter notebook customer_segmentation_with_viz.py
```

Or rename to `.ipynb`:
```bash
mv customer_segmentation_with_viz.py customer_segmentation.ipynb
jupyter notebook
```

---

## 📖 Usage

### Quick Start

1. Open the notebook in Jupyter
2. Run cells sequentially (Shift + Enter)
3. Observe visualizations and results as they generate
4. **All visualizations are automatically saved** to `visualizations/` folder
5. Find exported CSV files in `outputs/` directory

**Runtime**: ~20-30 seconds for complete analysis

**What happens automatically**:
- ✅ Creates `visualizations/` and `outputs/` directories
- ✅ Saves 10 high-resolution PNG plots
- ✅ Exports 4 CSV files with results
- ✅ Displays all visualizations inline in notebook

### Customization

**Adjust number of customers/transactions:**
```python
# Cell 3 - Modify these parameters
transactions_df = generate_synthetic_transactions(
    n_customers=2000,    # Change this
    n_transactions=20000  # Change this
)
```

**Change cluster range:**
```python
# Cell 10 & 11 - Modify K range
k_range = range(2, 11)  # Test K from 2 to 10
```

**Customize uplift assumptions:**
```python
# Cell 17 - Adjust based on your business
uplift_assumptions = {
    'High Value': {'retention_improvement': 0.05, 'revenue_multiplier': 1.05},
    'Churn Risk': {'retention_improvement': 0.10, 'revenue_multiplier': 1.10},
    # Modify values...
}
```

---

## 📁 Project Structure

```
customer-segmentation/
│
├── customer_segmentation_with_viz.py   # Main Jupyter notebook (with viz export)
├── requirements.txt                    # Python dependencies
├── README.md                          # This file
├── LICENSE                            # MIT License
├── .gitignore                         # Git ignore rules
├── CONTRIBUTING.md                    # Contribution guidelines
│
├── outputs/                           # Generated data files
│   ├── cluster_profiles.csv          # Segment characteristics
│   ├── revenue_uplift_estimation.csv # Financial impact analysis
│   ├── customers_with_clusters.csv   # Customer assignments
│   └── synthetic_transactions.csv    # Raw transaction data
│
└── visualizations/                    # Generated plots (10 PNG files)
    ├── 01_transaction_distributions.png
    ├── 02_rfm_feature_distributions.png
    ├── 03_feature_correlation_heatmap.png
    ├── 04_pca_before_clustering.png
    ├── 05_elbow_curve.png
    ├── 06_silhouette_scores.png
    ├── 07_pca_clusters.png
    ├── 08_cluster_feature_comparison.png
    ├── 09_revenue_uplift_comparison.png
    └── 10_customer_distribution_pie.png
```

---

## 🔬 Methodology

### 1. Data Generation
- **Synthetic Dataset**: 2,000 customers, 20,000 transactions
- **Realistic Distributions**:
  - Gamma distribution for transaction amounts
  - Exponential distribution for customer activity
  - Normal distribution for engagement scores
  - Beta distribution for discount usage

### 2. Feature Engineering (RFM + Engagement)

| Feature | Description | Business Impact |
|---------|-------------|-----------------|
| **Recency** | Days since last purchase | Identifies active vs. dormant customers |
| **Frequency** | Total number of transactions | Measures customer loyalty |
| **Monetary** | Total customer spend | Identifies high-value customers |
| **Avg Discount** | Average discount rate used | Reveals price sensitivity |
| **Avg Engagement** | Average engagement score | Measures product interest |
| **Avg Order Value** | Average transaction size | Indicates purchasing power |
| **Customer Lifetime** | Inverse recency metric | Activity level indicator |

### 3. Machine Learning Pipeline

```
Raw Data → RFM Features → StandardScaler → K-Means Clustering
                             ↓
                         PCA (2D) → Visualization
```

#### Preprocessing
- **StandardScaler**: Normalize features to zero mean, unit variance
- **PCA**: Reduce to 2 dimensions for visualization (preserves 50-60% variance)

#### Clustering
- **Algorithm**: K-Means (Euclidean distance)
- **Optimization Metrics**:
  - Elbow Method: Identifies optimal K where adding clusters provides diminishing returns
  - Silhouette Score: Measures cluster quality (-1 to 1, higher is better)
- **Selection**: Automatically chooses K with highest silhouette score

### 4. Business Interpretation

#### Automatic Segment Labeling Rules:
- **High Value**: High monetary + Low recency + High frequency
- **Churn Risk**: High recency + Low frequency  
- **Price Sensitive**: High discount + Low monetary
- **Low Engagement**: Low engagement + Low monetary
- **Loyal Customers**: High frequency + High monetary
- **New/Occasional**: Low frequency + Recent

#### Revenue Uplift Estimation
Conservative assumptions based on segment type:
- Churn Risk: 10% retention improvement
- High Value: 5% upsell improvement  
- Low Engagement: 8% activation improvement
- Price Sensitive: 3% conversion improvement

---

## 📊 Results

### Sample Output Summary

```
📊 CLUSTERING RESULTS:
   • Optimal Number of Clusters: 2-5 (data-dependent)
   • Silhouette Score: 0.25-0.35 (typical range)
   • Total Customers Analyzed: 1,800-2,000

🎯 TYPICAL SEGMENTS IDENTIFIED:
   • High Value (20-30%): Best customers, high spend & frequency
   • Churn Risk (30-40%): At-risk customers, need retention
   • Price Sensitive (25-35%): Discount-driven shoppers
   • Low Engagement (10-20%): Inactive customers

💰 REVENUE IMPACT:
   • Current Revenue: $1.5M - $2.5M (synthetic data)
   • Estimated Uplift: $200K - $400K
   • Uplift Percentage: 10-20%
```

### Output Files

1. **cluster_profiles.csv**: Statistical summary of each segment
   - Mean recency, frequency, monetary values
   - Customer count per segment
   - Segment names and interpretations
   
2. **revenue_uplift_estimation.csv**: Financial impact by segment
   - Current revenue per segment
   - Estimated uplift potential
   - Uplift percentage
   
3. **customers_with_clusters.csv**: Customer-level cluster assignments
   - All RFM features
   - Assigned cluster/segment for each customer
   
4. **synthetic_transactions.csv**: Raw transaction data
   - Transaction-level details
   - Customer IDs, dates, amounts, discounts, engagement

5. **visualizations/** (10 PNG files): All analysis plots
   - High-resolution (300 DPI)
   - Publication-ready
   - Automatically generated

---

## 📈 Visualizations

The notebook automatically generates **10 professional visualizations** saved to the `visualizations/` folder:

### 1. Transaction Distribution Analysis
Understand the raw data patterns and distributions.

![Transaction Distributions](visualizations/01_transaction_distributions.png)

*Shows: Amount, discount, engagement score, and transactions-per-customer distributions*

---

### 2. RFM Feature Distributions
Visualize the engineered customer features.

![RFM Feature Distributions](visualizations/02_rfm_feature_distributions.png)

*Shows: Recency, frequency, monetary, discount, engagement, and order value distributions*

---

### 3. Feature Correlation Heatmap
Identify relationships between customer attributes.

![Feature Correlation Heatmap](visualizations/03_feature_correlation_heatmap.png)

*Shows: Correlation matrix revealing which features are related*

---

### 4. PCA Visualization (Before Clustering)
See the customer data in 2D space before segmentation.

![PCA Before Clustering](visualizations/04_pca_before_clustering.png)

*Shows: Customer distribution in principal component space*

---

### 5. Elbow Curve Analysis
Determine optimal number of clusters using the elbow method.

![Elbow Curve](visualizations/05_elbow_curve.png)

*Shows: Inertia vs number of clusters - look for the "elbow"*

---

### 6. Silhouette Score Analysis
Measure cluster quality for different K values.

![Silhouette Scores](visualizations/06_silhouette_scores.png)

*Shows: Cluster quality metric - higher score = better defined clusters*

---

### 7. Customer Segments in PCA Space
Visualize the final cluster assignments.

![PCA Clusters](visualizations/07_pca_clusters.png)

*Shows: Distinct customer segments with cluster centers in 2D space*

---

### 8. Cluster Feature Comparison
Compare normalized feature values across segments.

![Cluster Feature Comparison](visualizations/08_cluster_feature_comparison.png)

*Shows: Bar chart comparing characteristics of each segment*

---

### 9. Revenue Uplift Analysis
Quantify the financial opportunity by segment.

![Revenue Uplift Comparison](visualizations/09_revenue_uplift_comparison.png)

*Shows: Current revenue vs. estimated uplift potential*

---

### 10. Customer Distribution
See the size and proportion of each segment.

![Customer Distribution](visualizations/10_customer_distribution_pie.png)

*Shows: Pie chart of customer distribution across segments*

---

All visualizations are:
- ✅ **High Resolution**: 300 DPI for presentations
- ✅ **Publication Ready**: Proper labels, legends, and styling
- ✅ **Automatically Saved**: No manual export needed
- ✅ **GitHub Friendly**: Display directly in README

---

## 🔑 Key Findings

### Insights from Typical Analysis

1. **Customer Distribution is Imbalanced**
   - Most customers fall into 1-2 dominant segments
   - Smaller segments often represent high-value or high-risk groups

2. **RFM Features are Highly Predictive**
   - Recency and Frequency strongly correlate with customer value
   - Monetary value alone is insufficient for segmentation

3. **Engagement Matters**
   - High engagement scores predict future purchases
   - Low engagement + low recency = churn risk

4. **Discount Sensitivity Varies Widely**
   - Price-sensitive segments respond to promotions
   - High-value segments less influenced by discounts

5. **Significant Revenue Opportunities**
   - Churn prevention has highest absolute impact
   - High-value upselling has best ROI

### Actionable Recommendations

| Segment | Priority | Action |
|---------|----------|--------|
| **High Value** | 🔴 Critical | VIP programs, exclusive access, personalization |
| **Churn Risk** | 🔴 Critical | Win-back campaigns, satisfaction surveys, incentives |
| **Price Sensitive** | 🟡 Medium | Promotional campaigns, bundle deals, loyalty points |
| **Low Engagement** | 🟡 Medium | Re-engagement emails, educational content, special offers |

---

## 🛠️ Technologies Used

### Core Libraries
- **pandas** (2.0.3): Data manipulation and analysis
- **numpy** (1.24.3): Numerical computing
- **scikit-learn** (1.3.0): Machine learning algorithms
- **matplotlib** (3.7.2): Data visualization
- **seaborn** (0.12.2): Statistical visualizations
- **scipy** (1.11.1): Scientific computing

### Development Environment
- **Jupyter Notebook**: Interactive development
- **Python 3.8+**: Programming language

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your changes (`git commit -m 'Add some AmazingFeature'`)
4. **Push** to the branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

### Contribution Ideas
- Add support for real-world datasets
- Implement additional clustering algorithms (DBSCAN, Hierarchical)
- Create interactive visualizations with Plotly
- Add time-series analysis for segment migration
- Build a Streamlit dashboard
- Add statistical tests for cluster validity
- Implement automated reporting

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2024 [Your Name]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions...
```

---

## 👤 Author

**Your Name**

- GitHub: [@yourusername](https://github.com/yourusername)
- LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourprofile)
- Email: your.email@example.com

---

## 🙏 Acknowledgments

- **RFM Analysis Methodology**: Database marketing principles
- **K-Means Algorithm**: scikit-learn documentation
- **Visualization Design**: seaborn gallery
- **Statistical Distributions**: numpy/scipy documentation
- **Inspiration**: Real-world customer segmentation use cases

### References
- [RFM Analysis Guide](https://en.wikipedia.org/wiki/RFM_(market_research))
- [K-Means Clustering](https://scikit-learn.org/stable/modules/clustering.html#k-means)
- [Silhouette Score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.silhouette_score.html)
- [Customer Segmentation Best Practices](https://www.optimove.com/resources/learning-center/customer-segmentation)

---

## 🎓 Learning Resources

If you're new to customer segmentation or machine learning, check out:

1. **K-Means Clustering**: [StatQuest Video](https://www.youtube.com/watch?v=4b5d3muPQmA)
2. **RFM Analysis**: [Data Science Central](https://www.datasciencecentral.com/rfm-analysis/)
3. **Feature Engineering**: [Kaggle Course](https://www.kaggle.com/learn/feature-engineering)
4. **Unsupervised Learning**: [Coursera ML Course](https://www.coursera.org/learn/machine-learning)

---

## 📞 Support

If you have questions or run into issues:

1. Check the [Issues](https://github.com/yourusername/customer-segmentation/issues) page
2. Open a new issue with detailed description
3. Reach out via email or LinkedIn

---

## 🗺️ Roadmap

Future enhancements planned:

- [ ] Add support for CSV data import
- [ ] Implement DBSCAN and hierarchical clustering
- [ ] Create interactive Plotly visualizations
- [ ] Build Streamlit web dashboard
- [ ] Add time-series segmentation tracking
- [ ] Implement A/B testing framework
- [ ] Add customer lifetime value (CLV) prediction
- [ ] Create automated email reporting
- [ ] Add Docker containerization
- [ ] Build REST API for predictions

---

## ⭐ Star History

If you find this project helpful, please consider giving it a star! ⭐

---

<div align="center">

**Made with ❤️ and Python**

[⬆ Back to Top](#-customer-segmentation-using-k-means-clustering)

</div>
