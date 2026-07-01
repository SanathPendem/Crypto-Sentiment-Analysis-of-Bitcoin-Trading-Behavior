# Bitcoin Sentiment & Trader Performance Analysis

This project analyzes the relationship between Bitcoin market sentiment (Fear & Greed Index) and the performance of traders on the Hyperliquid exchange. 

The analysis is structured to uncover hidden patterns, evaluate the impact of market regimes on profitability, and provide actionable insights for quantitative trading strategies.

## Project Structure

- `01_data_exploration.ipynb`: Loads the datasets, handles missing values, and aligns timestamps.
- `02_eda.ipynb`: Exploratory Data Analysis covering sentiment distributions and basic trader KPIs.
- `03_correlation_analysis.ipynb`: Statistical analysis linking sentiment indices to trader profitability and volume.
- `04_advanced_analysis.ipynb`: Pattern discovery, K-Means clustering of traders, and strategy regime-testing.
- `05_summary_and_insights.md`: Executive summary of key findings and actionable recommendations.
- `data/`: Folder to hold the input datasets.
- `outputs/`: Folder where processed datasets and generated plots are saved.

## Setup Instructions

1. **Prerequisites**: Ensure you have Python 3.9+ installed.
2. **Install Dependencies**:
   Run the following command in your terminal to install the required packages:
   ```bash
   pip install -r requirements.txt
   ```
3. **Data Placement**: 
   Ensure that your datasets are placed inside the `data/` directory with the following names:
   - `fear_greed_index.csv`
   - `historical_data.csv`

## Running the Analysis

The project is designed to be run sequentially. You can use Jupyter Notebook or JupyterLab to execute the notebooks:

```bash
jupyter notebook
```

Run them in the following order:
1. `01_data_exploration.ipynb` (This will generate the `outputs/cleaned_merged_data.parquet` file)
2. `02_eda.ipynb`
3. `03_correlation_analysis.ipynb`
4. `04_advanced_analysis.ipynb`

Alternatively, you can run the entire pipeline programmatically using `nbconvert` or execute the cells directly in any IDE that supports `.ipynb` files (e.g., VS Code).

## Visual Outputs

Below are key visualizations generated during the analysis:

### Bitcoin Fear & Greed Index Over Time
![Sentiment Over Time](outputs/sentiment_over_time.png)

### Average PnL & Win Rate by Sentiment Regime
![PnL and Win Rate by Regime](outputs/pnl_by_regime.png)

### Trader Segmentation (Smart Money Analysis)
![Trader Segments](outputs/trader_segments.png)

## Findings & Conclusions
Please refer to `05_summary_and_insights.md` for a complete breakdown of the analytical insights and recommended trading strategies derived from this project.
