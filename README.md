# BTC Alpha Engine

Adaptive BTC alpha engine with derivatives-based signals, walk-forward research, and paper/live trading on Hyperliquid.

## Architecture Overview

```
CoinGlass Derivatives Data ──┐
                              ├── Feature Pipeline ── Model Ensemble ── Risk Manager ── Order Router
Hyperliquid Price Data ───────┘        │                     │                │              │
                                  Feature Store         Model Registry    Account State   Paper Broker
                                       │                     │                │         (or Hyperliquid)
                                    Labels             Walk-Forward         Day State
                                                       Validation          Kill Switch
```

**Horizons**: 1h, 4h, 8h, 12h, 24h  
**Models**: Logistic Regression, Random Forest, LightGBM, XGBoost (+ optional LSTM)  
**Data Sources**: CoinGlass (funding, OI, liquidations, long/short, taker flow), Hyperliquid (price, execution)

## Risk Rule Semantics

### Rule 1: Daily Loss Limit (5%)

- **Opening equity** is captured at **00:00 UTC** each trading day
- **Daily loss floor** = `opening_equity × 0.95`
- Checked on **every account update** (every fill and every periodic equity check)
- If `current_equity < daily_loss_floor` → **breach**: flatten positions (if configured), disable trading

### Rule 2: EOD Trailing Loss Limit (5%)

- **EOD high water mark** updates **only from end-of-day equity** at 00:00 UTC, **not from intraday peaks**
- **EOD trailing floor** = `eod_high_water_mark × 0.95`
- Checked on every account update
- If `current_equity < eod_trailing_floor` → **breach**: flatten positions (if configured), disable trading

### On Breach

1. `can_trade` is set to `False`
2. If `flatten_on_breach: true`, all positions are closed immediately
3. Breach reason and timestamp are logged and persisted to the `day_state` table
4. Trading remains disabled until the next 00:00 UTC reset (if `auto_reset_next_day: true`) or until operator intervention

### Trading Day

- Resets at **00:00 UTC**
- New day: opening equity is captured, EOD HWM is updated from previous day's closing equity, daily floor is recalculated, `can_trade` is re-enabled

## Setup

### Prerequisites

- Python 3.11+
- Poetry or pip
- PostgreSQL (recommended) or SQLite (default for dev)

### Installation

```bash
# Clone the repo
cd btc_alpha_engine

# Install dependencies with pip
pip install -e ".[postgres]"  # with PostgreSQL support
# or
pip install -e .              # SQLite only

# Copy environment file
cp .env.example .env
# Edit .env with your API keys
```

### Environment Variables

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | No | DB connection string (default: SQLite) |
| `COINGLASS_API_KEY` | Yes (for data) | CoinGlass API v3 key |
| `HYPERLIQUID_API_KEY` | No | Hyperliquid API key (for live trading only) |
| `HYPERLIQUID_API_SECRET` | No | Hyperliquid API secret |
| `HYPERLIQUID_WALLET_ADDRESS` | No | Hyperliquid wallet address |
| `HYPERLIQUID_BASE_URL` | No | Default: testnet URL |
| `LIVE_TRADING_ENABLED` | No | `false` (default) |
| `PAPER_MODE` | No | `true` (default) |
| `FLATTEN_ON_BREACH` | No | `true` (default) |

### Database Bootstrap

```bash
# Create tables and seed instruments
python scripts/bootstrap_db.py

# Or use Alembic for migrations
alembic upgrade head
```

### Historical Backfill

```bash
# Backfill all CoinGlass data from 2023-01-01
python scripts/backfill_coinglass.py --symbol BTC --start 2023-01-01

# Custom date range
python scripts/backfill_coinglass.py --symbol BTC --start 2024-01-01 --end 2024-06-01
```

### Train Models

```bash
# Run walk-forward training with default settings
python scripts/train_walk_forward.py

# Specific horizons
python scripts/train_walk_forward.py --horizons 4,8,24

# With evolutionary search (slower but finds better configs)
python scripts/train_walk_forward.py --evo-search
```

### Promote Models

```bash
# Auto-promote candidates with Sharpe > 0.5
python scripts/promote_models.py --min-sharpe 0.5

# Dry run
python scripts/promote_models.py --dry-run

# Promote specific model
python scripts/promote_models.py --model-id lgbm_h4
```

### Run Paper Trading

```bash
# Start paper trading with $100k
python scripts/paper_trade.py --equity 100000
```

This starts an hourly decision loop that:
1. Refreshes data from CoinGlass
2. Runs all promoted models
3. Aggregates signals with Sharpe-weighted ensemble
4. Checks cross-horizon consensus
5. Sizes position based on volatility targeting and drawdown headroom
6. Executes via paper broker
7. Monitors equity and risk limits every 60 seconds
8. Resets day state at 00:00 UTC

### Enable Shadow/Live Mode

**WARNING**: Live trading submits real orders. Proceed with extreme caution.

1. Set environment variables:
```bash
LIVE_TRADING_ENABLED=true
PAPER_MODE=false
HYPERLIQUID_WALLET_ADDRESS=0x...
HYPERLIQUID_API_SECRET=...
```

2. Run with confirmation:
```bash
python scripts/shadow_live.py --confirm
```

**Note**: Live order submission requires EIP-712 message signing which depends on the Hyperliquid Python SDK. The adapter is structured but signing is marked as TODO. Use paper mode until signing is implemented and verified.

## Project Structure

```
btc_alpha_engine/
├── pyproject.toml              # Dependencies and project config
├── .env.example                # Environment variable template
├── alembic.ini                 # Alembic migration config
├── config/
│   ├── assets.yaml             # Instrument universe
│   ├── data_sources.yaml       # API endpoints and settings
│   ├── model_registry.yaml     # Model types, hyperparams, promotion criteria
│   ├── risk_limits.yaml        # Risk rules, kill switch, exposure limits
│   ├── walk_forward.yaml       # Walk-forward validation settings
│   └── live_trading.yaml       # Live/paper trading settings
├── migrations/                 # Alembic migrations
├── scripts/
│   ├── bootstrap_db.py         # Create DB and seed instruments
│   ├── backfill_coinglass.py   # Historical data backfill
│   ├── train_walk_forward.py   # Model training pipeline
│   ├── paper_trade.py          # Start paper trading
│   ├── shadow_live.py          # Shadow/live trading
│   └── promote_models.py       # Promote trained models
├── src/
│   ├── common/                 # Config, logging, types, time utilities
│   ├── data/                   # CoinGlass client, Hyperliquid client, ingestion
│   ├── storage/                # SQLAlchemy models, DB session management
│   ├── features/               # Feature computation (price, funding, OI, liquidation, flow, regime)
│   ├── labels/                 # Forward-return labels, triple-barrier
│   ├── models/                 # BaseModel, logistic, RF, LightGBM, XGBoost, regime gate
│   ├── research/               # Walk-forward, scoring, selection, evolutionary search
│   ├── portfolio/              # Ensemble, consensus, sizing, stops, constraints
│   ├── risk/                   # Account state, drawdown rules, kill switch, exposure
│   ├── execution/              # Order router, paper broker, Hyperliquid adapter
│   ├── live/                   # Inference loop, trade loop, health checks
│   └── orchestrator/           # Scheduler, research/training/live cycles
└── tests/
    ├── conftest.py             # Fixtures with synthetic data
    ├── unit/                   # Unit tests
    └── integration/            # Integration test stubs
```

## Running Tests

```bash
# All tests
pytest

# With coverage
pytest --cov=src --cov-report=term-missing

# Specific test file
pytest tests/unit/test_risk.py -v

# Skip slow integration tests
pytest -m "not slow"
```

## Configuration

All configuration is in YAML files under `config/`. Key settings:

- **risk_limits.yaml**: Daily loss limit (5%), EOD trailing limit (5%), max leverage, kill switch thresholds
- **walk_forward.yaml**: Train/test/purge/embargo windows, cost assumptions, simulation settings
- **model_registry.yaml**: Model types, hyperparameter spaces, promotion criteria, evolutionary search settings
- **live_trading.yaml**: Feature flags, order settings, health check intervals

## Feature List

| Category | Features |
|---|---|
| Price | Returns (1h-24h), realized vol, RSI, price vs MA, momentum, range |
| Funding | Level, change, z-score, persistence, extreme flags, cumulative |
| Open Interest | Level, change, acceleration, z-score, divergence vs price, correlation |
| Liquidation | Imbalance, magnitude, rolling sums, shock z-score, cascade flag |
| Flow | Long/short ratio, taker buy/sell ratio, net flow, z-scores, extremes |
| Regime | Trend up/down, mean revert, crowded long/short, panic flush, squeeze |
| Interaction | Funding × OI, liquidation × taker flow, funding × LS ratio |

## Checklist: Manual Steps Required

- [ ] Obtain a CoinGlass API v3 key and set `COINGLASS_API_KEY`
- [ ] Verify CoinGlass endpoint payloads match the v3 docs (response formats may vary by plan tier)
- [ ] For live trading: set up a Hyperliquid wallet and configure keys
- [ ] For live trading: implement EIP-712 signing in `hyperliquid_adapter.py` (use Hyperliquid Python SDK)
- [ ] For PostgreSQL: create the database and set `DATABASE_URL`
- [ ] Review risk limits in `config/risk_limits.yaml` before trading
- [ ] Run backfill and verify data quality before training models
- [ ] Promote models only after reviewing walk-forward reports
- [ ] Run paper trading for at least 2 weeks before considering live
