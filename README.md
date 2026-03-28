# Trader Performance vs Market Sentiment

## Objective
The objective of this project is to analyze how Bitcoin market sentiment (Fear vs Greed) influences trader behavior and performance.

---

## Dataset
- Bitcoin Market Sentiment (Fear/Greed Index)
- Historical Trader Data (Hyperliquid)

---

## Methodology

### Data Preparation
- Cleaned datasets and handled missing values
- Converted timestamps into daily format
- Merged datasets using date

### Feature Engineering
- Profit & Loss (PnL)
- Win Rate (profitable trades ratio)
- Trade Frequency
- Leverage usage
- Trader Segmentation:
  - High vs Low leverage
  - Frequent vs Infrequent traders

---

## Key Insights

- Traders perform better during **Greed** periods  
- Leverage increases during Greed → higher risk-taking  
- Trade frequency increases during **Fear** → panic trading  
- High leverage traders perform poorly during Fear periods  

---

## Strategy Recommendations

### Strategy 1: Risk Management During Fear
- Reduce leverage
- Avoid overtrading
- Focus on capital preservation

### Strategy 2: Momentum Strategy During Greed
- Use trend-following strategies
- Increase position size moderately
- Maintain proper risk management



---

## Tools & Technologies

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Jupyter Notebook  

---

## Conclusion

This project demonstrates that market sentiment has a strong impact on trader behavior and performance. By adapting strategies based on Fear and Greed conditions, traders can manage risk more effectively and improve overall profitability.