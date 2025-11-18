# Architecture & Logic

This document explains the system architecture, data flow, and core logic of the ChatGPT Trading Bot.

## File Structure

```
ChatGPT_Trading_Bot/
│
├── README.md                    # Project overview and basic setup
│
├── tradingBot.ipynb             # Main notebook containing all logic
│   │
│   ├── Part 1: Problem Definition
│   │   └── MDP formulation for stock trading
│   │
│   ├── Part 2: Setup & Imports
│   │   ├── Package installation (FinRL, stable-baselines3)
│   │   └── Library imports
│   │
│   ├── Part 3: Data Download
│   │   └── Yahoo Finance data fetching
│   │
│   ├── Part 4: Data Preprocessing
│   │   ├── Technical indicators (MACD, RSI, CCI, DX)
│   │   └── Turbulence index calculation
│   │
│   ├── Part 5: Environment Design
│   │   └── Stock trading environment setup
│   │
│   ├── Part 6: DRL Training
│   │   └── Ensemble strategy (A2C, PPO, DDPG)
│   │
│   └── Part 7: Backtesting & Trading
│       ├── Performance analysis
│       └── Alpaca trade execution
│
└── wiki/                        # Documentation
    ├── Home.md
    ├── Installation.md
    ├── Architecture.md
    ├── API-Reference.md
    └── Contributing.md
```

### Generated Directories (Runtime)

When the notebook runs, it creates:

```
datasets/                   # Downloaded stock data
trained_models/             # Saved DRL model weights
tensorboard_log/            # Training metrics
├── a2c/
├── ppo/
└── ddpg/
results/                    # Trading results and account values
```

## System Architecture Diagram

```mermaid
flowchart TB
    subgraph DataLayer["Data Layer"]
        YF[Yahoo Finance API]
        FE[Feature Engineering]
        TI[Technical Indicators]
    end

    subgraph ProcessingLayer["Processing Layer"]
        PP[Preprocessor]
        TV[Train/Val/Test Split]
    end

    subgraph EnvironmentLayer["Environment Layer"]
        MDP[MDP Environment]
        SS[State Space]
        AS[Action Space]
        RF[Reward Function]
    end

    subgraph ModelLayer["Model Layer"]
        A2C[A2C Agent]
        PPO[PPO Agent]
        DDPG[DDPG Agent]
        ENS[Ensemble Selector]
    end

    subgraph EvaluationLayer["Evaluation Layer"]
        BT[Backtesting]
        PM[Performance Metrics]
    end

    subgraph ExecutionLayer["Execution Layer"]
        ALP[Alpaca API]
        ORD[Order Execution]
    end

    YF --> PP
    PP --> FE
    FE --> TI
    TI --> TV
    TV --> MDP

    MDP --> SS
    MDP --> AS
    MDP --> RF

    SS --> A2C
    SS --> PPO
    SS --> DDPG

    A2C --> ENS
    PPO --> ENS
    DDPG --> ENS

    ENS --> BT
    BT --> PM

    PM --> ALP
    ALP --> ORD
```

## Data Flow

### Stage 1: Data Acquisition

```
Yahoo Finance API → Raw OHLCV Data → DataFrame
```

The `YahooDownloader` class fetches:
- **Open, High, Low, Close** prices
- **Volume** data
- **Date** and **Day of week**

```python
# Data structure after download
columns = ['date', 'open', 'high', 'low', 'close', 'volume', 'tic', 'day']
```

### Stage 2: Feature Engineering

```
Raw Data → Technical Indicators → Turbulence Index → Processed Data
```

**Technical Indicators Calculated:**

| Indicator | Description | Purpose |
|-----------|-------------|---------|
| MACD | Moving Average Convergence Divergence | Trend momentum |
| RSI_30 | Relative Strength Index (30-period) | Overbought/oversold |
| CCI_30 | Commodity Channel Index (30-period) | Price deviation |
| DX_30 | Directional Movement Index (30-period) | Trend strength |

**Turbulence Index:**
- Measures extreme asset price fluctuations
- Used for risk management during volatile periods
- Higher values indicate market stress

### Stage 3: Environment Construction

The trading environment is modeled as a **Markov Decision Process (MDP)**:

#### State Space

The state at time `t` consists of:

```
State = [balance, stock_prices, stock_holdings, technical_indicators]
```

**Dimensions:**
- Balance: 1
- Stock prices: n_stocks
- Stock holdings: n_stocks
- Technical indicators: n_stocks × n_indicators

**Total state dimension**: `1 + 2n + (n × k)` where n=29 stocks, k=4 indicators = **175 dimensions**

#### Action Space

Actions represent trading decisions:

```
Action ∈ {-k, ..., -1, 0, 1, ..., k} for each stock
```

- **Positive values**: Buy shares
- **Zero**: Hold
- **Negative values**: Sell shares

Actions are normalized to `[-1, 1]` for neural network compatibility.

#### Reward Function

```
Reward(s, a, s') = Portfolio_Value(s') - Portfolio_Value(s)
```

The reward is the change in total portfolio value after taking action `a`.

### Stage 4: Model Training

```mermaid
flowchart LR
    subgraph Training["Training Loop"]
        direction TB
        T1[Load Historical Data]
        T2[Create Environment]
        T3[Train A2C Model]
        T4[Train PPO Model]
        T5[Train DDPG Model]
    end

    subgraph Validation["Validation"]
        direction TB
        V1[Evaluate on Validation Set]
        V2[Calculate Sharpe Ratios]
        V3[Select Best Model]
    end

    subgraph Rebalance["Rolling Window"]
        direction TB
        R1[Move Window Forward]
        R2[Retrain Models]
    end

    Training --> Validation
    Validation --> Rebalance
    Rebalance --> Training
```

**Ensemble Strategy Algorithm:**

1. **Initialize** with training data from `TRAIN_START_DATE` to `TRAIN_END_DATE`
2. For each rebalancing window:
   - Train A2C, PPO, DDPG models
   - Validate each on validation window
   - Calculate Sharpe ratio for each
   - Select model with highest Sharpe ratio
   - Retrain selected model on extended data
   - Trade using selected model
3. Repeat with rolling window

**Hyperparameters:**

| Algorithm | Key Parameters |
|-----------|---------------|
| A2C | n_steps=5, ent_coef=0.005, lr=0.0007 |
| PPO | n_steps=2048, ent_coef=0.01, lr=0.00025, batch_size=128 |
| DDPG | buffer_size=10000, lr=0.0005, batch_size=64 |

### Stage 5: Backtesting

```
Trading Simulation → Account Values → Performance Metrics
```

**Key Metrics Calculated:**

| Metric | Formula/Description |
|--------|---------------------|
| Sharpe Ratio | `(Annual Return - Risk Free) / Annual Volatility` |
| Calmar Ratio | `Annual Return / Max Drawdown` |
| Sortino Ratio | `(Return - Target) / Downside Deviation` |
| Max Drawdown | Maximum peak-to-trough decline |
| Annual Volatility | Annualized standard deviation of returns |

### Stage 6: Trade Execution

```
Trading Signal → Alpaca API → Market Order → Execution
```

**Decision Logic:**

```python
if expected_sharpe > threshold:
    action = BUY
elif expected_sharpe < -threshold:
    action = SELL
else:
    action = HOLD
```

## Core Algorithm: Rolling-Window Ensemble

```python
def run_ensemble_strategy():
    for window in rolling_windows:
        # Train all three models
        a2c_model = train_a2c(training_data)
        ppo_model = train_ppo(training_data)
        ddpg_model = train_ddpg(training_data)

        # Validate and get Sharpe ratios
        a2c_sharpe = validate(a2c_model, validation_data)
        ppo_sharpe = validate(ppo_model, validation_data)
        ddpg_sharpe = validate(ddpg_model, validation_data)

        # Select best model
        best_model = select_best([a2c_sharpe, ppo_sharpe, ddpg_sharpe])

        # Retrain on extended data
        best_model.retrain(extended_data)

        # Trade
        execute_trades(best_model, trading_period)

        # Roll window forward
        advance_window()
```

## Environment Configuration

### Key Environment Parameters

```python
env_kwargs = {
    "hmax": 100,                    # Maximum shares per trade
    "initial_amount": 1000000,      # Starting capital
    "buy_cost_pct": 0.001,          # Buy transaction cost (0.1%)
    "sell_cost_pct": 0.001,         # Sell transaction cost (0.1%)
    "state_space": 175,             # State dimension
    "stock_dim": 29,                # Number of stocks (DOW 30 - 1)
    "tech_indicator_list": INDICATORS,
    "action_space": 29,             # Action dimension
    "reward_scaling": 1e-4,         # Reward normalization factor
    "print_verbosity": 5            # Logging frequency
}
```

### Window Configuration

```python
rebalance_window = 63    # Days between model retraining (~3 months)
validation_window = 63   # Days for validation and trading
```

## Neural Network Architecture

Each DRL agent uses a neural network as the policy:

```
Input Layer (175 neurons)
    ↓
Hidden Layer 1 (64 neurons, ReLU)
    ↓
Hidden Layer 2 (64 neurons, ReLU)
    ↓
Output Layer
    ├── Actor: 29 neurons (action probabilities)
    └── Critic: 1 neuron (state value)
```

## Risk Management

### Turbulence-Based Risk Control

When turbulence exceeds threshold:
- Reduce position sizes
- Avoid new positions
- Consider moving to cash

```python
turbulence_threshold = 203.4  # Calculated from historical data
```

### Position Sizing

```python
max_shares_per_stock = 100
max_portfolio_allocation = 1 / n_stocks  # Equal weight default
```

## Performance Benchmarking

The strategy is benchmarked against:
- **DOW Jones Industrial Average (^DJI)**
- **S&P 500 (^GSPC)**
- **NASDAQ 100 (^NDX)**

Comparison metrics include cumulative returns, volatility, and risk-adjusted returns.
