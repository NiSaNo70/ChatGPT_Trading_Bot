# Contributing Guide

Thank you for your interest in contributing to the ChatGPT Trading Bot! This guide will help you get started with development, testing, and submitting your contributions.

## Table of Contents

- [Development Setup](#development-setup)
- [Running Tests](#running-tests)
- [Code Style Guidelines](#code-style-guidelines)
- [Contribution Workflow](#contribution-workflow)
- [Areas for Contribution](#areas-for-contribution)

---

## Development Setup

### Prerequisites

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/ChatGPT_Trading_Bot.git
   cd ChatGPT_Trading_Bot
   ```

3. **Set up the development environment**:
   ```bash
   # Create virtual environment
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate

   # Install dependencies
   pip install setuptools==64.0.2
   pip install wrds
   pip install git+https://github.com/AI4Finance-LLC/FinRL-Library.git
   pip install alpaca-py

   # Install development dependencies
   pip install jupyter pytest black flake8 mypy
   ```

4. **Add upstream remote**:
   ```bash
   git remote add upstream https://github.com/llSourcell/ChatGPT_Trading_Bot.git
   ```

---

## Running Tests

### Testing Strategies

Since the codebase is a Jupyter notebook, testing requires special consideration:

### 1. Cell-by-Cell Validation

Run each notebook cell sequentially and verify outputs:

```python
# In Jupyter, use shift+enter to execute cells
# Verify expected outputs match documentation
```

### 2. Unit Testing Individual Functions

Extract functions for unit testing:

```python
# test_preprocessing.py
import pytest
import pandas as pd
import numpy as np
from finrl.meta.preprocessor.preprocessors import FeatureEngineer

def test_feature_engineer_initialization():
    """Test FeatureEngineer creates correct indicators"""
    fe = FeatureEngineer(
        use_technical_indicator=True,
        tech_indicator_list=['macd', 'rsi_30'],
        use_turbulence=True
    )
    assert fe.use_technical_indicator == True
    assert 'macd' in fe.tech_indicator_list

def test_data_shape():
    """Test downloaded data has correct structure"""
    from finrl.meta.preprocessor.yahoodownloader import YahooDownloader

    df = YahooDownloader(
        start_date='2023-01-01',
        end_date='2023-01-31',
        ticker_list=['AAPL']
    ).fetch_data()

    assert 'close' in df.columns
    assert 'volume' in df.columns
    assert len(df) > 0

def test_nan_handling():
    """Test that preprocessing handles NaN values"""
    # Create sample data with NaN
    df = pd.DataFrame({
        'close': [100, np.nan, 102],
        'volume': [1000, 1100, np.nan]
    })

    processed = df.fillna(0).replace(np.inf, 0)
    assert not processed.isna().any().any()
```

### 3. Integration Testing

Test the complete workflow with reduced parameters:

```python
# test_integration.py
import pytest
from finrl.config_tickers import DOW_30_TICKER
from finrl.meta.preprocessor.yahoodownloader import YahooDownloader
from finrl.meta.preprocessor.preprocessors import FeatureEngineer

@pytest.mark.slow
def test_full_data_pipeline():
    """Test data download and preprocessing pipeline"""
    # Use short date range for testing
    df = YahooDownloader(
        start_date='2023-01-01',
        end_date='2023-01-31',
        ticker_list=['AAPL', 'MSFT']
    ).fetch_data()

    fe = FeatureEngineer(
        use_technical_indicator=True,
        tech_indicator_list=['macd', 'rsi_30'],
        use_turbulence=True
    )

    processed = fe.preprocess_data(df)
    processed = processed.fillna(0)

    assert 'macd' in processed.columns
    assert 'turbulence' in processed.columns
```

### 4. Running Tests

```bash
# Run all tests
pytest tests/ -v

# Run specific test file
pytest tests/test_preprocessing.py -v

# Run tests with markers
pytest tests/ -m "not slow" -v

# Run with coverage
pytest tests/ --cov=. --cov-report=html
```

### 5. Backtesting Validation

Compare results against known benchmarks:

```python
def test_backtest_metrics():
    """Verify backtest calculations are correct"""
    from finrl.plot import backtest_stats
    import pandas as pd

    # Create sample account values
    dates = pd.date_range('2023-01-01', periods=100)
    values = [1000000 * (1 + 0.001 * i) for i in range(100)]

    df = pd.DataFrame({
        'date': dates,
        'account_value': values
    })

    stats = backtest_stats(account_value=df)

    assert stats['Annual return'] > 0
    assert stats['Sharpe ratio'] is not None
```

---

## Code Style Guidelines

The codebase follows these conventions (inferred from the existing code):

### Python Style

1. **Follow PEP 8** with these specifics:
   - 4 spaces for indentation (no tabs)
   - Maximum line length: 100 characters
   - Two blank lines between top-level definitions
   - One blank line between method definitions

2. **Import Organization**:
   ```python
   # Standard library imports
   import os
   import datetime
   import warnings

   # Third-party imports
   import pandas as pd
   import numpy as np
   import matplotlib.pyplot as plt

   # Local imports
   from finrl.config_tickers import DOW_30_TICKER
   from finrl.meta.preprocessor.yahoodownloader import YahooDownloader
   ```

3. **Naming Conventions**:
   ```python
   # Variables and functions: snake_case
   train_start_date = '2020-01-01'
   def fetch_data():
       pass

   # Constants: UPPER_SNAKE_CASE
   TRAIN_START_DATE = '2020-01-01'
   DOW_30_TICKER = [...]

   # Classes: PascalCase
   class YahooDownloader:
       pass
   ```

4. **Dictionary Formatting**:
   ```python
   # Good
   env_kwargs = {
       "hmax": 100,
       "initial_amount": 1000000,
       "buy_cost_pct": 0.001,
   }

   # Avoid
   env_kwargs = {"hmax": 100, "initial_amount": 1000000}
   ```

### Notebook Style

1. **Markdown Cells**:
   - Use headers to organize sections (`#`, `##`, `###`)
   - Include clear explanations before code cells
   - Add references and links where appropriate

2. **Code Cells**:
   - Keep cells focused on single tasks
   - Add comments for complex logic
   - Suppress warnings at the notebook start:
     ```python
     import warnings
     warnings.filterwarnings("ignore")
     ```

3. **Output Management**:
   - Clear unnecessary outputs before committing
   - Keep important outputs for documentation purposes

### Linting and Formatting

```bash
# Format code with Black
black *.py --line-length 100

# Check style with flake8
flake8 *.py --max-line-length 100

# Type checking (optional)
mypy *.py --ignore-missing-imports
```

---

## Contribution Workflow

### 1. Create a Feature Branch

```bash
# Update your fork
git fetch upstream
git checkout main
git merge upstream/main

# Create feature branch
git checkout -b feature/your-feature-name
```

### 2. Make Your Changes

- Write clear, documented code
- Follow the style guidelines
- Add tests for new functionality
- Update documentation if needed

### 3. Test Your Changes

```bash
# Run the notebook to ensure it works
jupyter notebook tradingBot.ipynb

# Run any unit tests
pytest tests/ -v
```

### 4. Commit Your Changes

```bash
# Stage changes
git add .

# Commit with descriptive message
git commit -m "Add feature: description of changes"
```

**Commit Message Format**:
```
type: short description

- Detailed bullet points if needed
- Reference issues: Fixes #123
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

### 5. Push and Create Pull Request

```bash
# Push to your fork
git push origin feature/your-feature-name
```

Then create a Pull Request on GitHub with:
- Clear title and description
- Reference to related issues
- Screenshots/outputs if applicable

---

## Areas for Contribution

### High-Priority Areas

1. **Additional DRL Algorithms**
   - Implement SAC (Soft Actor-Critic)
   - Add TD3 (Twin Delayed DDPG)
   - Integrate transformer-based models

2. **Extended Asset Support**
   - Cryptocurrency trading (BTC, ETH)
   - Forex markets
   - Options trading

3. **Enhanced Risk Management**
   - Stop-loss implementation
   - Position sizing algorithms
   - Portfolio diversification constraints

4. **Improved Backtesting**
   - Walk-forward optimization
   - Monte Carlo simulations
   - Transaction cost modeling

### Documentation Improvements

1. **Tutorials**
   - Step-by-step video guides
   - Jupyter notebook tutorials
   - Parameter tuning guides

2. **API Documentation**
   - Expanded code examples
   - Edge case documentation
   - Performance benchmarks

### Code Quality

1. **Testing**
   - Unit test coverage
   - Integration tests
   - Performance benchmarks

2. **Refactoring**
   - Modularize notebook into Python scripts
   - Add type hints
   - Improve error handling

---

## Code of Conduct

### Expected Behavior

- Be respectful and inclusive
- Provide constructive feedback
- Focus on the code, not the person
- Help others learn and grow

### Not Acceptable

- Harassment or discrimination
- Trolling or insulting comments
- Publishing others' private information
- Unethical use of the trading bot

---

## Getting Help

If you need assistance:

1. **Check Documentation**: Review this wiki first
2. **Search Issues**: Look for similar questions on GitHub Issues
3. **Ask Questions**: Open a new issue with the `question` label
4. **Community**: Join discussions in the repository

---

## Recognition

Contributors are recognized in:
- GitHub Contributors list
- Release notes (for significant contributions)
- Project documentation

Thank you for contributing to the ChatGPT Trading Bot!
