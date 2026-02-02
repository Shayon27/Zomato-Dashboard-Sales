
📊 Zomato FY25 Strategic Analysis & FY26 Forecast Model

🚀 Project Overview

Role Simulation: Lead Data Scientist at Zomato

Objective: To analyze Zomato's strategic pivot from a pure-play food delivery aggregator to a hybrid Quick Commerce ecosystem. This project quantifies the impact of the 'Blinkit' acquisition and forecasts FY26 revenue trajectories under structural business model shifts.

By leveraging synthetic data generation anchored to actual FY25 public financial reports (₹20,243 Cr), this analysis simulates real-world constraints where granular internal data is unavailable, necessitating probabilistic modeling.


Key Insights Visualized:

Revenue Trend: Monthly revenue growth tracked against specific seasonal peaks (Diwali, New Year).

The "Blinkit Effect": A stacked area chart demonstrating the structural shift in revenue mix from Food Delivery to Quick Commerce.

Efficiency Matrix: A correlation heatmap analyzing the impact of Marketing Spend and New User acquisition on topline revenue.

Strategic Forecast: A Holt-Winters Exponential Smoothing model applied with a 1.5x Structural Break multiplier to simulate the inventory-led model shift in FY26.

🛠️ Technical Approach

1. Realistic Data Generation

Instead of using random numbers, the script implements a sophisticated data generation engine that:

Anchors to Actuals: Matches exact quarterly public targets (e.g., Q1: ₹4,206 Cr).

Simulates Seasonality: Injects multipliers for October (Festive) and December (Year-end).
* Dynamic Segmentation: Programmatically decays Food Delivery share while accelerating Blinkit share month-over-month.

2. Time Series Forecasting

Library: statsmodels.tsa.holtwinters

Model: Triple Exponential Smoothing (Holt-Winters) with additive seasonality.

Custom Logic: Implemented a specific post-forecast adjustment to account for the business model pivot (Structural Break), reflecting higher revenue recognition in inventory-led Quick Commerce.

💻 Installation & Usage

Clone the repository:

git clone [https://github.com/yourusername/zomato-analysis.git](https://github.com/yourusername/zomato-analysis.git)



Install dependencies:

pip install pandas numpy matplotlib seaborn statsmodels



Run the analysis:

python zomato_sales_analysis.py



📂 Code Structure

# Snippet: Structural Break Logic
# Applying a multiplier to simulate the business model shift to Quick Commerce
forecast_adjusted = forecast * 1.5 



The core logic is contained within zomato_sales_analysis.py, which handles:

Data Synthesis

Pandas Transformations

Matplotlib/Seaborn Visualizations

Statistical Modeling

👤 Author

Shayon Ghosh

 Data Scientist | Analyst

www.linkedin.com/in/shayon-ghosh-572a77260 | shayon27.github.io/Portfolio/ 

Disclaimer: This project simulates a business scenario using synthetic data based on public constraints. It is for educational and portfolio purposes only.
