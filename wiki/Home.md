# ChatGPT Trading Bot - Developer Wiki

Welcome to the ChatGPT Trading Bot Developer Wiki. This documentation provides comprehensive information for developers looking to understand, use, or contribute to this automated stock trading system.

## Overview

The ChatGPT Trading Bot is an automated stock trading system that leverages **Deep Reinforcement Learning (DRL)** to make trading decisions. Originally presented at ICAIF 2020, this implementation uses an ensemble strategy combining multiple DRL algorithms to optimize trading performance on DOW 30 stocks.

### How It Works

The bot follows a systematic approach to automated trading:

1. **Data Acquisition**: Downloads historical stock price data (OHLCV) from Yahoo Finance
2. **Feature Engineering**: Calculates technical indicators (MACD, RSI, CCI, DX) and turbulence index
3. **Environment Simulation**: Creates a Markov Decision Process (MDP) trading environment
4. **Model Training**: Trains ensemble of DRL agents (A2C, PPO, DDPG) using rolling-window validation
5. **Backtesting**: Evaluates strategy performance against market benchmarks
6. **Trade Execution**: Executes buy/sell orders via Alpaca brokerage API

## Key Features

- **Ensemble Strategy**: Combines A2C, PPO, and DDPG algorithms to select the best-performing model
- **Rolling-Window Rebalancing**: Automatically retrains models at regular intervals (configurable window size)
- **Technical Indicators**: Incorporates MACD, RSI, CCI, and DX indicators for informed decision-making
- **Turbulence Index**: Risk management through market volatility assessment
- **Backtesting Suite**: Comprehensive performance metrics including Sharpe ratio, Calmar ratio, and max drawdown
- **Live Trading Integration**: Direct connection to Alpaca brokerage for executing real trades
- **Configurable Parameters**: Adjustable hyperparameters for each DRL algorithm

## Tech Stack & Dependencies

### Core Framework

| Component | Technology | Purpose |
|-----------|------------|---------|
| Runtime | Python 3.7+ | Core programming language |
| Notebook | Jupyter/Google Colab | Interactive development environment |
| DRL Library | FinRL | Reinforcement learning framework for finance |
| ML Backend | Stable Baselines 3 | DRL algorithm implementations |
| Deep Learning | PyTorch | Neural network computation |

### Data & Analysis

| Package | Purpose |
|---------|---------|
| pandas | Data manipulation and analysis |
| numpy | Numerical computations |
| matplotlib | Data visualization and plotting |
| stockstats | Technical indicator calculations |

### Trading & Finance

| Service/Package | Purpose |
|-----------------|---------|
| Yahoo Finance API | Historical stock data retrieval |
| Alpaca API | Live trading execution |
| pyfolio | Backtesting and performance analytics |

### Optional Deployment

| Service | Purpose |
|---------|---------|
| Vercel | Automated deployment and cron scheduling |
| Flask | Web framework for API endpoints |
| Firebase | Database and hosting (optional) |

## Project Structure

```
ChatGPT_Trading_Bot/
├── README.md              # Project overview and quick start
├── tradingBot.ipynb       # Main trading bot implementation
└── wiki/                  # Developer documentation
    ├── Home.md            # This file
    ├── Installation.md    # Setup instructions
    ├── Architecture.md    # System design and data flow
    ├── API-Reference.md   # Code documentation
    └── Contributing.md    # Contribution guidelines
```

## Quick Links

- [Installation & Getting Started](Installation.md)
- [Architecture & Logic](Architecture.md)
- [API / Code Reference](API-Reference.md)
- [Contributing Guidelines](Contributing.md)

## Disclaimer

**Risk Warning**: This trading bot is provided for educational purposes. Do NOT invest money you are not willing to lose. Automated trading involves significant financial risk. Past performance does not guarantee future results.

## Credits

- Original notebook by [AI4Finance Foundation](https://github.com/AI4Finance-Foundation/FinRL)
- Trading API by [Alpaca Markets](https://alpaca.markets/)
- Video tutorial by Siraj Raval
