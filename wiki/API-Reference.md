# API / Code Reference

This document provides detailed documentation of the most important classes, functions, and their usage within the ChatGPT Trading Bot.

## Table of Contents

- [Data Module](#data-module)
- [Preprocessing Module](#preprocessing-module)
- [Environment Module](#environment-module)
- [Agent Module](#agent-module)
- [Backtesting Module](#backtesting-module)
- [Trading Module](#trading-module)

---

## Data Module

### YahooDownloader

Downloads historical stock data from Yahoo Finance API.

```python
from finrl.meta.preprocessor.yahoodownloader import YahooDownloader
```

#### Constructor

```python
YahooDownloader(
    start_date: str,
    end_date: str,
    ticker_list: list
)
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `start_date` | str | Start date in format 'YYYY-MM-DD' |
| `end_date` | str | End date in format 'YYYY-MM-DD' |
| `ticker_list` | list | List of stock ticker symbols |

#### Methods

##### `fetch_data()`

Fetches OHLCV data for all specified tickers.

```python
df = YahooDownloader(
    start_date='2020-01-01',
    end_date='2021-01-01',
    ticker_list=['AAPL', 'GOOGL', 'MSFT']
).fetch_data()
```

**Returns:** `pandas.DataFrame`

**Output Columns:**
- `date` - Trading date
- `open` - Opening price
- `high` - Highest price
- `low` - Lowest price
- `close` - Adjusted closing price
- `volume` - Trading volume
- `tic` - Ticker symbol
- `day` - Day of week (0-6)

**API Limits:** 2,000 requests/hour per IP (48,000/day)

---

## Preprocessing Module

### FeatureEngineer

Calculates technical indicators and prepares data for model training.

```python
from finrl.meta.preprocessor.preprocessors import FeatureEngineer
```

#### Constructor

```python
FeatureEngineer(
    use_technical_indicator: bool = True,
    tech_indicator_list: list = INDICATORS,
    use_turbulence: bool = True,
    user_defined_feature: bool = False
)
```

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `use_technical_indicator` | bool | True | Calculate technical indicators |
| `tech_indicator_list` | list | INDICATORS | List of indicators to calculate |
| `use_turbulence` | bool | True | Calculate turbulence index |
| `user_defined_feature` | bool | False | Use custom features |

#### Methods

##### `preprocess_data(df)`

Processes raw data and adds technical indicators.

```python
fe = FeatureEngineer(
    use_technical_indicator=True,
    tech_indicator_list=['macd', 'rsi_30', 'cci_30', 'dx_30'],
    use_turbulence=True
)
processed = fe.preprocess_data(df)
```

**Parameters:**
- `df` (DataFrame): Raw stock data from YahooDownloader

**Returns:** `pandas.DataFrame` with additional columns:
- `macd` - MACD indicator
- `rsi_30` - 30-period RSI
- `cci_30` - 30-period CCI
- `dx_30` - 30-period DX
- `turbulence` - Turbulence index

### data_split

Splits data into training and testing sets.

```python
from finrl.meta.preprocessor.preprocessors import data_split

train = data_split(processed, TRAIN_START_DATE, TRAIN_END_DATE)
test = data_split(processed, TEST_START_DATE, TEST_END_DATE)
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `df` | DataFrame | Processed stock data |
| `start` | str | Start date 'YYYY-MM-DD' |
| `end` | str | End date 'YYYY-MM-DD' |

**Returns:** `pandas.DataFrame`

---

## Environment Module

### StockTradingEnv

OpenAI Gym-compatible environment for stock trading simulation.

```python
from finrl.meta.env_stock_trading.env_stocktrading import StockTradingEnv
```

#### Environment Configuration

```python
env_kwargs = {
    "hmax": 100,                 # Max shares per transaction
    "initial_amount": 1000000,   # Starting capital
    "buy_cost_pct": 0.001,       # Buy commission (0.1%)
    "sell_cost_pct": 0.001,      # Sell commission (0.1%)
    "state_space": 175,          # State dimension
    "stock_dim": 29,             # Number of stocks
    "tech_indicator_list": ['macd', 'rsi_30', 'cci_30', 'dx_30'],
    "action_space": 29,          # Action dimension
    "reward_scaling": 1e-4,      # Reward normalization
    "print_verbosity": 5         # Log frequency
}
```

#### Key Methods

##### `reset()`

Resets environment to initial state.

```python
state = env.reset()
```

**Returns:** Initial state array

##### `step(action)`

Takes action and returns new state, reward, and status.

```python
next_state, reward, done, info = env.step(action)
```

**Parameters:**
- `action` (array): Trading actions for each stock [-1, 1]

**Returns:**
- `next_state` - New state array
- `reward` - Portfolio value change
- `done` - Episode completion flag
- `info` - Additional information dict

---

## Agent Module

### DRLEnsembleAgent

Manages ensemble of DRL agents with rolling-window training.

```python
from finrl.agents.stablebaselines3.models import DRLEnsembleAgent
```

#### Constructor

```python
DRLEnsembleAgent(
    df: pandas.DataFrame,
    train_period: tuple,
    val_test_period: tuple,
    rebalance_window: int,
    validation_window: int,
    **env_kwargs
)
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `df` | DataFrame | Processed stock data |
| `train_period` | tuple | (start_date, end_date) for training |
| `val_test_period` | tuple | (start_date, end_date) for validation/testing |
| `rebalance_window` | int | Days between retraining (default: 63) |
| `validation_window` | int | Days for validation period (default: 63) |
| `**env_kwargs` | dict | Environment configuration |

#### Methods

##### `run_ensemble_strategy()`

Executes the complete ensemble training and trading strategy.

```python
A2C_model_kwargs = {
    'n_steps': 5,
    'ent_coef': 0.005,
    'learning_rate': 0.0007
}

PPO_model_kwargs = {
    "ent_coef": 0.01,
    "n_steps": 2048,
    "learning_rate": 0.00025,
    "batch_size": 128
}

DDPG_model_kwargs = {
    "buffer_size": 10000,
    "learning_rate": 0.0005,
    "batch_size": 64
}

timesteps_dict = {
    'a2c': 10000,
    'ppo': 10000,
    'ddpg': 10000
}

df_summary = ensemble_agent.run_ensemble_strategy(
    A2C_model_kwargs,
    PPO_model_kwargs,
    DDPG_model_kwargs,
    timesteps_dict
)
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `A2C_model_kwargs` | dict | A2C hyperparameters |
| `PPO_model_kwargs` | dict | PPO hyperparameters |
| `DDPG_model_kwargs` | dict | DDPG hyperparameters |
| `timesteps_dict` | dict | Training steps per algorithm |

**Returns:** `pandas.DataFrame` with summary:
- `Iter` - Iteration number
- `Val Start/End` - Validation period
- `Model Used` - Selected model
- `A2C/PPO/DDPG Sharpe` - Sharpe ratios

### DRLAgent

Individual DRL agent for single-model training.

```python
from finrl.agents.stablebaselines3.models import DRLAgent
```

#### Methods

##### `get_model(model_name, model_kwargs)`

Creates a DRL model instance.

```python
agent = DRLAgent(env=env_train)
model = agent.get_model(
    model_name="a2c",
    model_kwargs={
        'n_steps': 5,
        'ent_coef': 0.005,
        'learning_rate': 0.0007
    }
)
```

##### `train_model(model, tb_log_name, total_timesteps)`

Trains the model.

```python
trained_model = agent.train_model(
    model=model,
    tb_log_name='a2c',
    total_timesteps=10000
)
```

---

## Backtesting Module

### backtest_stats

Calculates comprehensive performance statistics.

```python
from finrl.plot import backtest_stats

stats = backtest_stats(account_value=df_account_value)
```

**Parameters:**
- `account_value` (DataFrame): Daily account values with columns `date`, `account_value`

**Returns:** `pandas.Series` with metrics:
- `Annual return` - Annualized return percentage
- `Cumulative returns` - Total return
- `Annual volatility` - Annualized standard deviation
- `Sharpe ratio` - Risk-adjusted return
- `Calmar ratio` - Return / Max drawdown
- `Max drawdown` - Maximum peak-to-trough decline
- `Sortino ratio` - Downside risk-adjusted return

### backtest_plot

Generates visualization comparing strategy to benchmark.

```python
from finrl.plot import backtest_plot

backtest_plot(
    df_account_value,
    baseline_ticker='^DJI',
    baseline_start=start_date,
    baseline_end=end_date
)
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `df` | DataFrame | Account values over time |
| `baseline_ticker` | str | Benchmark index ('^DJI', '^GSPC', '^NDX') |
| `baseline_start` | str | Start date for benchmark |
| `baseline_end` | str | End date for benchmark |

### get_baseline

Fetches benchmark index data.

```python
from finrl.plot import get_baseline

baseline_df = get_baseline(
    ticker="^DJI",
    start='2021-01-01',
    end='2022-01-01'
)
```

---

## Trading Module

### TradingClient (Alpaca)

Interface to Alpaca brokerage for executing trades.

```python
from alpaca.trading.client import TradingClient

trading_client = TradingClient(
    api_key='YOUR_API_KEY',
    secret_key='YOUR_SECRET_KEY',
    paper=True  # Paper trading mode
)
```

#### Methods

##### `get_account()`

Retrieves account information.

```python
account = trading_client.get_account()
print(f"Buying Power: {account.buying_power}")
print(f"Portfolio Value: {account.portfolio_value}")
```

##### `submit_order(order_data)`

Submits a trade order.

```python
from alpaca.trading.requests import MarketOrderRequest
from alpaca.trading.enums import OrderSide, TimeInForce

market_order = MarketOrderRequest(
    symbol="AAPL",
    qty=10,
    side=OrderSide.BUY,
    time_in_force=TimeInForce.DAY
)

order = trading_client.submit_order(order_data=market_order)
```

### MarketOrderRequest

Request object for market orders.

```python
from alpaca.trading.requests import MarketOrderRequest
from alpaca.trading.enums import OrderSide, TimeInForce

order = MarketOrderRequest(
    symbol="AAPL",           # Stock symbol
    qty=10,                  # Number of shares
    side=OrderSide.BUY,      # BUY or SELL
    time_in_force=TimeInForce.DAY  # Order validity
)
```

**Parameters:**

| Parameter | Type | Options | Description |
|-----------|------|---------|-------------|
| `symbol` | str | Any valid ticker | Stock symbol |
| `qty` | int | Any positive integer | Number of shares |
| `side` | OrderSide | BUY, SELL | Trade direction |
| `time_in_force` | TimeInForce | DAY, GTC, IOC, FOK | Order duration |

### LimitOrderRequest

Request object for limit orders.

```python
from alpaca.trading.requests import LimitOrderRequest

limit_order = LimitOrderRequest(
    symbol="BTC/USD",
    limit_price=17000,
    notional=4000,           # Dollar amount instead of qty
    side=OrderSide.BUY,
    time_in_force=TimeInForce.GTC
)
```

---

## Configuration Constants

### Default Indicators

```python
from finrl.config import INDICATORS

INDICATORS = ['macd', 'rsi_30', 'cci_30', 'dx_30']
```

### DOW 30 Tickers

```python
from finrl.config_tickers import DOW_30_TICKER

DOW_30_TICKER = [
    'AXP', 'AMGN', 'AAPL', 'BA', 'CAT', 'CSCO', 'CVX', 'GS', 'HD', 'HON',
    'IBM', 'INTC', 'JNJ', 'KO', 'JPM', 'MCD', 'MMM', 'MRK', 'MSFT', 'NKE',
    'PG', 'TRV', 'UNH', 'CRM', 'VZ', 'V', 'WBA', 'WMT', 'DIS', 'DOW'
]
```

### Directory Paths

```python
from finrl.config import (
    DATA_SAVE_DIR,        # datasets/
    TRAINED_MODEL_DIR,    # trained_models/
    TENSORBOARD_LOG_DIR,  # tensorboard_log/
    RESULTS_DIR           # results/
)
```

---

## Example: Complete Workflow

```python
# 1. Import libraries
import pandas as pd
from finrl.config_tickers import DOW_30_TICKER
from finrl.meta.preprocessor.yahoodownloader import YahooDownloader
from finrl.meta.preprocessor.preprocessors import FeatureEngineer
from finrl.agents.stablebaselines3.models import DRLEnsembleAgent
from finrl.plot import backtest_stats

# 2. Download data
df = YahooDownloader(
    start_date='2020-01-01',
    end_date='2023-01-01',
    ticker_list=DOW_30_TICKER
).fetch_data()

# 3. Feature engineering
fe = FeatureEngineer(
    use_technical_indicator=True,
    tech_indicator_list=['macd', 'rsi_30', 'cci_30', 'dx_30'],
    use_turbulence=True
)
processed = fe.preprocess_data(df)
processed = processed.fillna(0).replace(float('inf'), 0)

# 4. Configure environment
stock_dim = len(processed.tic.unique())
state_space = 1 + 2*stock_dim + 4*stock_dim

env_kwargs = {
    "hmax": 100,
    "initial_amount": 1000000,
    "buy_cost_pct": 0.001,
    "sell_cost_pct": 0.001,
    "state_space": state_space,
    "stock_dim": stock_dim,
    "tech_indicator_list": ['macd', 'rsi_30', 'cci_30', 'dx_30'],
    "action_space": stock_dim,
    "reward_scaling": 1e-4
}

# 5. Create ensemble agent
agent = DRLEnsembleAgent(
    df=processed,
    train_period=('2020-01-01', '2022-01-01'),
    val_test_period=('2022-01-01', '2023-01-01'),
    rebalance_window=63,
    validation_window=63,
    **env_kwargs
)

# 6. Train and trade
summary = agent.run_ensemble_strategy(
    A2C_model_kwargs={'n_steps': 5, 'ent_coef': 0.005},
    PPO_model_kwargs={'n_steps': 2048, 'ent_coef': 0.01},
    DDPG_model_kwargs={'buffer_size': 10000},
    timesteps_dict={'a2c': 10000, 'ppo': 10000, 'ddpg': 10000}
)

# 7. Analyze results
print(summary)
```
