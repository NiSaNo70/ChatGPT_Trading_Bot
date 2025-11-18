# Installation & Getting Started

This guide walks you through setting up the ChatGPT Trading Bot from scratch.

## Prerequisites

Before you begin, ensure you have the following:

### Required Software

- **Python 3.7 or higher**
- **pip** (Python package manager)
- **SWIG** (Required for building some dependencies)

### Required Accounts

- **Alpaca Account**: Sign up at [alpaca.markets](https://alpaca.markets/) for trading API access
  - You'll need your API Key and Secret Key
  - Start with Paper Trading (recommended for testing)

### Optional Services

- **Google Colab Account**: For cloud-based notebook execution
- **Vercel Account**: For automated deployment and scheduling

## Installation Methods

### Method 1: Google Colab (Recommended for Beginners)

The easiest way to get started is using Google Colab:

1. Download `tradingBot.ipynb` from the repository
2. Go to [Google Colab](https://colab.research.google.com)
3. Click **File > Upload notebook**
4. Upload the downloaded notebook
5. Run each cell sequentially

### Method 2: Local Installation

For local development:

```bash
# Clone the repository
git clone https://github.com/llSourcell/ChatGPT_Trading_Bot.git
cd ChatGPT_Trading_Bot

# Install system dependencies (Ubuntu/Debian)
sudo apt-get update
sudo apt-get install -y swig

# Install system dependencies (macOS)
brew install swig

# Create virtual environment (recommended)
python -m venv trading_env
source trading_env/bin/activate  # On Windows: trading_env\Scripts\activate

# Install core dependencies
pip install setuptools==64.0.2
pip install wrds
pip install git+https://github.com/AI4Finance-LLC/FinRL-Library.git
pip install alpaca-py
```

## Configuration

### Step 1: Alpaca API Setup

1. Create an account at [Alpaca Markets](https://alpaca.markets/)
2. Navigate to **API Keys** in your dashboard
3. Generate a new API key pair
4. Note both the **API Key ID** and **Secret Key**

### Step 2: Configure API Credentials

In the notebook, locate the trading client initialization (cell 48/52) and update with your credentials:

```python
from alpaca.trading.client import TradingClient

# For Paper Trading (recommended for testing)
trading_client = TradingClient(
    'YOUR_API_KEY_ID',      # Replace with your API Key
    'YOUR_SECRET_KEY',       # Replace with your Secret Key
    paper=True               # Set to True for paper trading
)

# For Live Trading (use with caution!)
trading_client = TradingClient(
    'YOUR_API_KEY_ID',
    'YOUR_SECRET_KEY',
    paper=False              # Set to False for live trading
)
```

### Step 3: Configure Trading Parameters

Adjust the training and trading periods in the notebook:

```python
# Training period for historical data
TRAIN_START_DATE = '2009-04-01'
TRAIN_END_DATE = '2021-01-01'

# Testing/validation period
TEST_START_DATE = '2021-01-01'
TEST_END_DATE = '2022-06-01'
```

### Step 4: Configure Trading Symbol

Modify the market order request for your desired stock:

```python
market_order_data = MarketOrderRequest(
    symbol="AAPL",           # Stock ticker symbol
    qty=1,                   # Number of shares
    side=OrderSide.BUY,      # BUY or SELL
    time_in_force=TimeInForce.DAY
)
```

## Hello World Example

Here's a minimal example to verify your installation:

```python
# Step 1: Import required libraries
import pandas as pd
from finrl.config_tickers import DOW_30_TICKER
from finrl.meta.preprocessor.yahoodownloader import YahooDownloader

# Step 2: Download sample stock data
print("Downloading stock data...")
df = YahooDownloader(
    start_date='2023-01-01',
    end_date='2023-06-01',
    ticker_list=['AAPL']  # Single stock for quick test
).fetch_data()

print(f"Downloaded {len(df)} records")
print(df.head())

# Step 3: Verify Alpaca connection (Paper Trading)
from alpaca.trading.client import TradingClient

trading_client = TradingClient(
    'YOUR_API_KEY',
    'YOUR_SECRET_KEY',
    paper=True
)

# Get account information
account = trading_client.get_account()
print(f"\nAccount Status: {account.status}")
print(f"Buying Power: ${account.buying_power}")
print(f"Portfolio Value: ${account.portfolio_value}")
```

Expected output:
```
Downloading stock data...
[*********************100%***********************]  1 of 1 completed
Shape of DataFrame: (XXX, 8)
Downloaded XXX records
         date       open       high  ...

Account Status: ACTIVE
Buying Power: $100000.00
Portfolio Value: $100000.00
```

## Running the Full Trading Bot

### Full Workflow Execution

1. **Start Jupyter Notebook**:
   ```bash
   jupyter notebook tradingBot.ipynb
   ```

2. **Run cells in order** (Kernel > Run All, or Shift+Enter for each cell):
   - Cells 1-14: Install packages and setup environment
   - Cells 15-24: Download and explore data
   - Cells 25-31: Feature engineering and preprocessing
   - Cells 32-36: Train DRL ensemble models
   - Cells 37-46: Backtest and analyze performance
   - Cells 47-52: Execute trades via Alpaca

### Expected Training Time

| Dataset Size | Hardware | Approximate Time |
|-------------|----------|------------------|
| 3 years | CPU | 30-60 minutes |
| 3 years | GPU (Colab) | 10-20 minutes |
| 10 years | GPU (Colab) | 1-2 hours |

## Automated Scheduling (Optional)

To run the bot automatically on a schedule:

### Using Vercel Cron Jobs

1. Create a Flask wrapper app:

```python
from flask import Flask, jsonify
import gdown

app = Flask(__name__)

@app.route('/run-colab')
def run_colab():
    # Download and execute notebook
    gdown.download(
        'https://drive.google.com/file/d/<notebook_id>',
        'colab.ipynb',
        quiet=False
    )
    return jsonify(message='Trading bot executed successfully')

if __name__ == '__main__':
    app.run()
```

2. Deploy to Vercel and configure cron in project settings
3. Set schedule (e.g., once daily at market open)

## Troubleshooting

### Common Issues

**Issue**: `ModuleNotFoundError: No module named 'finrl'`
```bash
pip install git+https://github.com/AI4Finance-LLC/FinRL-Library.git
```

**Issue**: `ModuleNotFoundError: No module named 'alpaca'`
```bash
pip install alpaca-py
```

**Issue**: SWIG-related build errors
```bash
# Ubuntu/Debian
sudo apt-get install swig

# macOS
brew install swig
```

**Issue**: Alpaca API authentication failed
- Verify your API keys are correct
- Ensure you're using paper trading keys for `paper=True`
- Check if your Alpaca account is fully approved

**Issue**: Yahoo Finance download fails
- Check your internet connection
- Verify the ticker symbols are valid
- Try reducing the date range

## Next Steps

After successful installation:

1. Review the [Architecture & Logic](Architecture.md) to understand the system design
2. Explore the [API Reference](API-Reference.md) for detailed code documentation
3. Check [Contributing Guidelines](Contributing.md) if you want to contribute
