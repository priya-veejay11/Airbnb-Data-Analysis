# Airbnb Data Analysis

Exploratory data analysis (EDA) of **10,000 Airbnb stay listings** (`stay_listings.csv`) performed using **Python**, **Pandas**, and **Matplotlib** in Google Colab to uncover insights on revenue, pricing, Superhost performance, and guest reviews.

## Objective

Analyze real-world CSV data using Pandas (`groupby()`, `sum()`, `agg()`) and visualize key trends with Matplotlib bar charts (`plot()`).

## Dataset Overview

- **File:** `stay_listings.csv`
- **Size:** 10,000 rows × 21 columns
- **Key numeric columns:** `bedrooms`, `bathrooms`, `guest_capacity`, `price_per_night_usd`, `cleaning_fee_usd`, `superhost`, `host_response_rate`, `instant_book`, `review_score`, `reviews_count`, `occupancy_rate_pct`, `annual_revenue_usd`, `high_demand`
- **Key categorical columns:** `listing_id`, `city`, `property_type`
- **Data quality:** Zero missing values across the 19 numeric columns inspected

## Key Insights

1. **Annual Revenue by Bedroom Count (`groupby` + `sum`)**
   - **0 bedrooms (studios):** `$10,337,800`
   - **1 bedroom:** `$83,841,400` *(highest total annual revenue—more than double 2-bedroom listings)*
   - **2 bedrooms:** `$34,109,500`
   - **3 bedrooms:** `$20,432,800`
   - **4 bedrooms:** `$12,536,800`

2. **Superhost vs. Non-Superhost Performance**
   - **Total Annual Revenue:** Non-Superhosts (`0`) generate `$89,475,800` vs. Superhosts (`1`) at `$71,782,500`
   - **Average Nightly Price:** Superhosts charge a higher average rate (**~$96.97/night**) compared to Non-Superhosts (**~$88.66/night**)

3. **Reviews by Instant Book**
   - **Non-Instant Book (`0`):** `263,644` total reviews
   - **Instant Book (`1`):** `228,460` total reviews

## Visualizations

All charts are rendered directly inside the Jupyter Notebook (`Data_analysis_on_CSV_files.ipynb`):
- Total Annual Revenue by Number of Bedrooms
- Average Nightly Price: Superhost vs. Non-Superhost
- Total Reviews by Instant Book Status
- Top Cities / Property Types by Total Annual Revenue

## Project Structure

```text
Airbnb-Data-Analysis/
├── Data_analysis_on_CSV_files.ipynb   # Google Colab notebook with code, outputs, and charts
├── stay_listings.csv                  # Airbnb dataset (10,000 rows × 21 columns)
└── README.md                          # Project documentation
```

## How to Run

### Option 1: Google Colab (Recommended)
1. Open `Data_analysis_on_CSV_files.ipynb` in GitHub and click **Open in Colab**.
2. Download `stay_listings.csv` from this repository and upload it to Colab's `sample_data/` folder via the left **Files** sidebar (or update the path in `pd.read_csv()`).
3. Click **Runtime → Run all** to reproduce all tables and charts.

### Option 2: Local Jupyter Notebook
1. Clone this repository:
   ```bash
   git clone https://github.com/priya-veejay11/Airbnb-Data-Analysis.git
   cd Airbnb-Data-Analysis
   ```
2. Install dependencies:
   ```bash
   pip install pandas matplotlib jupyter
   ```
3. Launch Jupyter Notebook, update the CSV path in `pd.read_csv()` if needed, and run all cells:
   ```bash
   jupyter notebook Data_analysis_on_CSV_files.ipynb
   ```
