# Smart Portfolio Optimizer

A Python-based portfolio optimization tool that uses Monte Carlo simulations to generate optimal investment portfolios based on historical stock performance and risk-return analysis.

## Features

- **Monte Carlo Simulation**: Simulates thousands of random portfolio combinations
- **Efficient Frontier Analysis**: Visualizes the risk-return tradeoff
- **Multiple Optimization Strategies**:
  - Maximum Sharpe Ratio (best risk-adjusted returns)
  - Minimum Volatility (lowest risk)
- **Real-time Data**: Fetches historical stock data from Yahoo Finance
- **Interactive Visualization**: Generates professional plots of the efficient frontier

## Requirements

- Python 3.7+
- yfinance
- numpy
- pandas
- matplotlib

## Installation

1. Clone the repository:
```bash
git clone https://github.com/404knightx84/Smart-Portfolio-Optimizer.git
cd Smart-Portfolio-Optimizer
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

Run the optimizer with:
```bash
python main.py
```

### Configuration

Edit `main.py` to customize:
- **TICKERS**: Stock symbols to include (default: AAPL, MSFT, GOOGL, AMZN, META)
- **START_DATE**: Historical data start date (default: 2020-01-01)
- **END_DATE**: Historical data end date (default: 2025-01-01)
- **RISK_FREE_RATE**: Risk-free rate for Sharpe ratio calculation (default: 0.01)
- **NUM_PORTFOLIOS**: Number of portfolios to simulate (default: 10000)

## Output

The tool generates:

1. **Optimal Portfolio Weights**:
   - Max Sharpe Ratio Portfolio (best risk-adjusted returns)
   - Min Volatility Portfolio (lowest risk)

2. **Efficient Frontier Plot**: A scatter plot showing all simulated portfolios with color-coded Sharpe ratios

Example results (AAPL, MSFT, GOOGL, AMZN, META, 2020-2025):
```
Max Sharpe Ratio Portfolio:
  AMZN: 91.53%
  GOOGL: 4.41%
  MSFT: 2.43%
  META: 1.00%
  AAPL: 0.63%

Min Volatility Portfolio:
  META: 36.53%
  AAPL: 28.64%
  GOOGL: 24.24%
  MSFT: 10.31%
  AMZN: 0.29%
```

## Project Structure

```
Smart-Portfolio-Optimizer/
├── main.py              # Entry point - configuration and visualization
├── optimizer.py         # Core portfolio optimization logic
├── requirements.txt     # Python dependencies
├── README.md           # This file
└── LICENSE             # License information
```

## How It Works

1. **Data Collection**: Fetches historical stock prices from Yahoo Finance
2. **Portfolio Simulation**: Generates random portfolio weights and calculates returns and volatility
3. **Performance Metrics**: Computes Sharpe ratio for each portfolio
4. **Optimization**: Identifies portfolios with maximum Sharpe ratio and minimum volatility
5. **Visualization**: Plots the efficient frontier showing risk-return relationship

## Technical Details

- **Returns Calculation**: Annual returns based on historical prices
- **Volatility**: Annualized standard deviation of returns
- **Sharpe Ratio**: (Portfolio Return - Risk-Free Rate) / Portfolio Volatility
- **Diversification**: Weights constrained between 0-100% per asset

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contributing

Contributions are welcome! Feel free to fork, modify, and submit pull requests.

## Author

404knightx84

## Disclaimer

This tool is for educational and research purposes only. Past performance does not guarantee future results. Always conduct your own research and consult with a financial advisor before making investment decisions.
