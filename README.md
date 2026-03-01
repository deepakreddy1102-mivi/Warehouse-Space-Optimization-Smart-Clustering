\# Warehouse Space Optimization using Smart Clustering



\## Project Overview

This project applies K-Means clustering to group 1,500 warehouse products into optimal storage zones based on their physical dimensions (Height, Width, Depth) and Average Daily Demand. The goal is to help warehouse managers reduce retrieval times, optimize space, and improve operational efficiency.



\## Domain

Supply Chain Optimization / Industrial AI



\## Tech Stack

\- Python 3.11

\- Pandas, NumPy

\- Scikit-learn (K-Means, PCA, t-SNE)

\- Matplotlib, Seaborn

\- Streamlit (interactive dashboard)



\## Project Pipeline

1\. Data Cleaning \& Imputation - handled nulls, duplicates, negative values, and outliers

2\. Exploratory Data Analysis - distributions, boxplots, correlation heatmap, pairplot

3\. Feature Scaling - StandardScaler for equal feature contribution

4\. Optimal K Selection - Elbow Method + Silhouette Score

5\. K-Means Clustering - 5 clusters identified

6\. Dimensionality Reduction - PCA and t-SNE for visualization

7\. Cluster Profiling - mapped clusters to warehouse zones

8\. Streamlit Dashboard - interactive app for exploring clusters



\## Warehouse Zones Identified

| Zone | Description | Avg Volume | Avg Demand |

|------|-------------|-----------|------------|

| Zone A | Compact Moderate Movers | 7,182 cm3 | ~41/day |

| Zone B | Tall Deep Low Movers | 19,146 cm3 | ~40/day |

| Zone C | Fast Movers (Near Exit) | 15,491 cm3 | ~89/day |

| Zone D | Flat Slow Movers (Deep Storage) | 11,330 cm3 | ~36/day |

| Zone E | Bulky Moderate Movers | 22,924 cm3 | ~47/day |



\## How to Run

1\. Clone the repo

2\. Install dependencies: pip install pandas numpy matplotlib seaborn scikit-learn streamlit

3\. Run the notebook: jupyter notebook

4\. Run the Streamlit app: streamlit run app.py

