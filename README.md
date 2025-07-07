# Quantitative Stock Selection & Portfolio Management System

A comprehensive quantitative finance project implementing a systematic stock selection strategy with monthly portfolio rebalancing, statistical analysis, and risk management capabilities.

## 🎯 Project Overview

This project implements a sophisticated quantitative trading strategy that combines momentum indicators, moving average relationships, and risk management principles to systematically select and manage a portfolio of Indian stocks. The system processes large financial datasets, applies complex filtering criteria, and performs comprehensive backtesting with statistical validation.

### Key Objectives
- **Data Processing**: Handle complex JSON financial data (67K+ ESV & 64K+ HOVER records)
- **Stock Selection**: Implement 10-condition filtering algorithm for systematic stock screening
- **Portfolio Management**: Execute monthly churning strategy with automated position sizing
- **Risk Analysis**: Comprehensive statistical testing and performance evaluation
- **Benchmark Comparison**: Alpha/Beta analysis against Nifty 50 index

## 📊 Performance Highlights

| Metric | Value |
|--------|-------|
| **Total Return** | 2.10% |
| **Annualized Return (CAGR)** | 3.79% |
| **Annualized Volatility** | 8.35% |
| **Maximum Drawdown** | -3.39% |
| **Sharpe Ratio** | 0.58 |
| **Sortino Ratio** | 0.82 |
| **Calmar Ratio** | 1.12 |
| **Beta (vs Nifty 50)** | 0.27 |
| **Alpha (Annualized)** | 0.29% |

## 🛠 Technical Implementation

### Data Engineering
- **Robust JSON Parsing**: Handled complex single-object JSON structure with 543 stock symbols
- **Data Quality Resolution**: Solved non-numeric text issues in moving average columns
- **Advanced Merging**: Successfully merged ESV and HOVER datasets on Symbol-Date pairs
- **Data Validation**: Comprehensive data integrity checks and cleaning procedures

### Quantitative Strategy
```python
# Core Filtering Conditions
1. Daily PDEMA20: -2 < value < 2 (Price momentum consolidation)
2. Daily RSI: 60 < value < 85 (Momentum with overbought protection)
3. Monthly RSI: > 40 (Long-term momentum confirmation)
4. Weekly RSI: > 40 (Medium-term momentum confirmation)
5-8. Moving Average Flags: DPA200, DPA50, HPA50, HBUCO (Trend confirmation)
```

### Portfolio Management
- **Dynamic Position Sizing**: Risk-based allocation based on total capital
- **Monthly Rebalancing**: Systematic churning on first trading day of each month
- **Transaction Logging**: Comprehensive tracking of 28 transactions across 118 trading days
- **Cash Management**: Intelligent handling of insufficient stock scenarios

## 🔧 Technologies Used

- **Python**: Core programming language
- **pandas**: Data manipulation and analysis
- **NumPy**: Numerical computations
- **Matplotlib/Seaborn**: Data visualization
- **scipy.stats**: Statistical testing and analysis
- **statsmodels**: Regression analysis and econometric modeling
- **yfinance**: Benchmark data acquisition
- **Google Colab**: Development environment

## 📈 Key Features

### 1. Advanced Data Processing
- **JSON Structure Recognition**: Automatically detected and parsed single-object JSON format
- **Error Handling**: Robust exception handling for data quality issues
- **Memory Optimization**: Efficient processing of 130K+ financial records

### 2. Quantitative Analysis
- **Multi-timeframe Analysis**: Daily, weekly, monthly, and hourly indicators
- **Statistical Validation**: T-tests, regression analysis, hypothesis testing
- **Monte Carlo Simulation**: 1,000-path simulation for robustness testing
- **Risk Metrics**: Comprehensive risk-adjusted performance evaluation

### 3. Visualization Suite
- **Equity Curves**: Portfolio value progression vs benchmark
- **Drawdown Analysis**: Risk visualization over time
- **Rolling Volatility**: Dynamic risk assessment
- **Return Distributions**: Statistical distribution analysis

### 4. Professional Reporting
- **Executive Summary**: Key performance indicators and insights
- **Statistical Testing**: Formal hypothesis testing with p-values
- **Assumptions Documentation**: Transparent methodology explanation
- **Challenge Analysis**: Honest assessment of limitations and solutions

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels yfinance
```

### Data Setup
1. Place `ESV DATA.txt` and `HOVER DATA.txt` in the data directory
2. Update the `YOUR_GDRIVE_PATH_TO_DATA_FOLDER` variable in the notebook
3. Ensure data files are accessible and properly formatted

### Running the Analysis
1. Open `Quantitative_Stock_Selection_&_Portfolio_Management_System_Devdhar.ipynb`
2. Execute cells sequentially from Section 1 through Section 9
3. Monitor console output for progress updates and results
4. Review generated visualizations and statistical reports

## 🔍 Key Challenges & Solutions

### Data Quality Issues
**Challenge**: Non-numeric text in moving average columns (DPA200, DPA50, HPA50)
**Solution**: Reinterpreted MA conditions as categorical string flags, enabling full filter implementation

### Complex Data Structure
**Challenge**: Misunderstood initial file format (assumed line-delimited JSON)
**Solution**: Developed robust parsing logic for single-object JSON structure

### Benchmark Data Acquisition
**Challenge**: yfinance API failures for Nifty 50 data
**Solution**: Implemented manual data sourcing with error handling

### Filter Selectivity
**Challenge**: Highly restrictive filtering led to limited stock selection
**Solution**: Documented trade-offs and implemented cash holding logic for no-selection periods

## 📋 Project Structure

```
├── .gitignore                          # Version control exclusions
├── README.md                           # Project documentation
├── Quantitative_Stock_Selection_&_Portfolio_Management_System_Devdhar.ipynb
└── data/                              # Data directory (not tracked)
    ├── ESV DATA.txt                   # End-of-day stock data
    └── HOVER DATA.txt                 # Technical indicator data
```

## 📊 Statistical Insights

### Hypothesis Testing
- **Portfolio vs Zero**: Mean daily return not significantly different from zero (p=0.6948)
- **Portfolio vs Nifty**: No significant difference in mean returns (p=0.5643)
- **Alpha Significance**: Generated alpha not statistically significant (p=0.980)

### Risk Analysis
- **Low Market Correlation**: Beta of 0.27 indicates low systematic risk
- **Moderate Volatility**: 8.35% annualized volatility vs 11.19% for Nifty 50
- **Controlled Drawdowns**: Maximum drawdown of -3.39% demonstrates risk management

### Monte Carlo Validation
- **Path Dependency**: 1,000 simulations showed robust performance distribution
- **Confidence Intervals**: 90% CI of [₹93,587 - ₹111,906] for final portfolio value
- **Downside Risk**: 34.1% probability of ending below initial investment

## 🎓 Learning Outcomes

This project demonstrates proficiency in:
- **Quantitative Finance**: Strategy development, backtesting, performance evaluation
- **Data Engineering**: Large dataset processing, cleaning, validation
- **Statistical Analysis**: Hypothesis testing, regression analysis, risk metrics
- **Python Programming**: Advanced pandas operations, object-oriented design
- **Problem Solving**: Creative solutions to data quality and technical challenges
- **Professional Documentation**: Comprehensive reporting and assumption tracking

## 🔮 Future Enhancements

1. **Alternative Data Sources**: Incorporate sentiment, news, or alternative datasets
2. **Machine Learning**: Implement ML-based stock selection and ranking
3. **Transaction Costs**: Add realistic cost modeling for practical implementation
4. **Risk Management**: Implement stop-losses and position-sizing optimization
5. **Strategy Optimization**: Parameter tuning and sensitivity analysis
6. **Real-time Implementation**: Develop live trading capabilities

## 📞 Contact

**Devdhar Patil**
- GitHub: [@Devdharpatil](https://github.com/Devdharpatil)
- Project Repository: [Quantitative-Stock-Selection-Portfolio-Management-System](https://github.com/Devdharpatil/Quantitative-Stock-Selection-Portfolio-Management-System)

---

*This project showcases advanced quantitative finance skills, demonstrating the ability to handle complex financial data, implement sophisticated trading strategies, and perform rigorous statistical analysis. The comprehensive approach to data quality challenges and transparent documentation of assumptions and limitations reflects professional-grade analytical capabilities.* 