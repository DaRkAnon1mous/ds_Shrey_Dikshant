# Bitcoin Trading Sentiment Analysis 📊

**A beginner-friendly data science project exploring how market psychology affects trading outcomes**

---
## Link to Colab Notebook : [Notebook_1](https://colab.research.google.com/drive/1XjpIB0rRJWufHaYNP_jnqFL0v3gKF7nD?usp=sharing)
## 🎯 Project Goal

As someone new to data science, I wanted to answer a simple question: **Does market sentiment (Fear vs Greed) actually affect how much money traders make?**

Using real trading data from Hyperliquid and the Bitcoin Fear & Greed Index, I analyzed thousands of trades to find patterns and insights.

---

## 📚 What I Did

### 1. **Data Cleaning**
- Loaded trading history and sentiment data
- Fixed date formats so they could be matched
- Handled missing values (some trades had incomplete data)
- Merged the two datasets together

### 2. **Exploratory Analysis**
- Looked at basic statistics (how many traders, trades, total volume)
- Created visualizations to understand the data
- Calculated win rates and profit/loss distributions

### 3. **Main Analysis: Sentiment Impact**
- Separated trades into "Fear" and "Greed" periods
- Compared average profits in each scenario
- Used a t-test to check if the difference is statistically significant
- **Finding**: [You'll fill this in after running your analysis]

### 4. **Trader Categorization**
- Grouped traders into 5 simple categories:
  - High Performers (high profits, lots of trades)
  - Consistent Winners (profitable with good win rates)
  - Average Traders (middle of the pack)
  - Casual Traders (few trades)
  - Heavy Losers (significant losses)

### 5. **Additional Insights**
- Which coins perform best in different sentiments
- What time of day/week is best for trading
- Simple recommendations based on the data

---

## 📊 Key Findings

> **Note**: Update these after running your analysis!

### Does Sentiment Matter?
- Analyzed X,XXX trades with sentiment data
- Average P&L during Fear: $X.XX
- Average P&L during Greed: $X.XX
- **Conclusion**: [Significant/Not significant] difference found

### Trader Success Rate
- XX% of traders are profitable overall
- High Performers show average win rates of XX%

### Best Times to Trade
- Best hour: XX:00
- Best day: [Day of week]

### Top Coins
1. [Coin 1]
2. [Coin 2]  
3. [Coin 3]
4. [Coin 4]
5. [Coin 5]

---

## 🛠️ Tools & Technologies

**Programming Language:**
- Python 3.x

**Libraries Used:**
- `pandas` - For data manipulation
- `numpy` - For numerical calculations
- `matplotlib` & `seaborn` - For creating charts
- `scipy` - For statistical tests (t-tests)

**Environment:**
- Google Colab (free, cloud-based Jupyter notebook)

---

## 📁 Project Structure

```
ds/
├── notebook_1.ipynb           # Main analysis (all code here)
├── csv_files/                 # Processed data
│   ├── cleaned_data.csv
│   ├── sentiment_analysis.csv
│   ├── trader_analysis.csv
│   ├── coin_analysis.csv
│   └── project_summary.csv
├── outputs/                   # Charts and visualizations
│   ├── 01_data_overview.png
│   ├── 02_sentiment_impact.png
│   ├── 03_trader_types.png
│   ├── 04_coin_performance.png
│   └── 05_timing_analysis.png
├── ds_report.pdf             # Final report
└── README.md                 # This file
```

---

## 🚀 How to Run This Project

### Option 1: Google Colab (Easiest!)

1. **Click here to open in Colab:** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)]([COLAB_LINK_HERE](https://colab.research.google.com/drive/1XjpIB0rRJWufHaYNP_jnqFL0v3gKF7nD?usp=sharing))

2. **Upload your data files:**
   - Click the folder icon on the left
   - Upload `historical_data.csv` and `fear_greed_index.csv`

3. **Run the notebook:**
   - Click `Runtime` → `Run all`
   - Wait for the analysis to complete (~5-10 minutes)

4. **Download results:**
   - All charts will appear in the `outputs/` folder
   - All data summaries in `csv_files/` folder
   - Download them to create your report

### Option 2: Local Setup

```bash
# Clone this repository
git clone https://github.com/yourusername/bitcoin-sentiment-analysis.git
cd bitcoin-sentiment-analysis

# Install required packages
pip install pandas numpy matplotlib seaborn scipy

# Open Jupyter Notebook
jupyter notebook notebook_1.ipynb
```

---

## 📈 Methodology (Simple Explanation)

### Statistical Testing
I used a **t-test** to compare Fear vs Greed performance. This is a standard statistical method that tells us if a difference is "real" or just random chance.

- **P-value < 0.05** = Significant (the difference is likely real)
- **P-value ≥ 0.05** = Not significant (could be random)

### Trader Categorization
I created simple rules based on total P&L and number of trades:
```python
if total_pnl > $500 and trades > 50:
    → "High Performer"
elif total_pnl > 0 and win_rate > 50%:
    → "Consistent Winner"
# ... and so on
```

### Analysis Approach
1. Clean the data first
2. Explore with basic statistics
3. Compare groups (Fear vs Greed)
4. Test if differences are significant
5. Visualize findings
6. Make recommendations

---

## 💡 What I Learned

### Technical Skills
- How to clean and merge real-world datasets
- Creating meaningful visualizations
- Running statistical tests properly
- Interpreting p-values and significance

### Data Science Process
- Start with data exploration before analysis
- Always check your data quality
- Visualizations help spot patterns
- Simple methods can reveal powerful insights

### Domain Knowledge
- Market sentiment is measurable
- Trader behavior varies significantly
- Timing can matter for trading
- Not all coins behave the same way


---

## 📝 Files Explained

### Data Files (csv_files/)
- **cleaned_data.csv**: The merged trading + sentiment dataset
- **sentiment_analysis.csv**: Fear vs Greed performance comparison
- **trader_analysis.csv**: Statistics for each trader
- **coin_analysis.csv**: How each coin performs
- **project_summary.csv**: Overall key metrics

### Visualizations (outputs/)
- **01_data_overview.png**: What the data looks like
- **02_sentiment_impact.png**: The main finding (Fear vs Greed)
- **03_trader_types.png**: Different trader categories
- **04_coin_performance.png**: Top coins analysis
- **05_timing_analysis.png**: Best times to trade

---

## 🔮 Future Improvements

If I had more time, I would:
- Add machine learning to predict profitable trades
- Analyze more coins and longer time periods
- Include transaction costs and fees in calculations
- Create an interactive dashboard
- Test different trading strategies with backtesting

---

## 📧 Contact

**Shrey Dikshant**
- Email: shreydikshant@gmail.com
- LinkedIn: 
- GitHub: 

---

## 🙏 Acknowledgments

- **Data Sources**: Hyperliquid (trading data), Alternative.me (Fear & Greed Index)
- **Tools**: Google Colab, Python, Pandas, Matplotlib
- **Inspiration**: Curiosity about whether market psychology affects trading

---

## 📄 License

This is a portfolio project for educational purposes. Feel free to learn from it!

---

## 💭 Final Thoughts

This was my first complete data science project working with real financial data. I learned that:

1. Real data is messy - cleaning takes time
2. Simple analyses can reveal interesting patterns
3. Visualizations really help communicate findings
4. Statistical significance matters

The process of going from raw CSVs to actionable insights was challenging but rewarding. I'm excited to apply these skills to more complex problems!

---

*Project completed as part of a data science job application - December 2024*