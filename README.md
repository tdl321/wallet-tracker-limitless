# Wallet Tracker — Limitless Prediction Market

Wallet surveillance and competitive intelligence tool for the Limitless prediction market on Base L2. Tracks positions, PnL, and trading patterns of specified wallet addresses.

## What This Does

- Polls the Limitless public API for wallet positions and PnL
- Persists snapshots to Parquet for historical analysis
- Exports Prometheus metrics for Grafana dashboards
- Tracks traded volume, win rates, and position sizing patterns

## Usage

```bash
# Track specific wallets
python scripts/run_tracker.py --wallets 0xABC,0xDEF

# Track wallets from file
python scripts/run_tracker.py --wallets-file wallets.txt
```

## Structure

```
src/wallet_tracker/     # Core tracking module
scripts/run_tracker.py  # CLI entry point
tests/                  # Test suite + fixtures
docs/                   # Wallet fleet analysis, strategy specs, retail flow guide
monitoring/             # Grafana dashboard
wallets.txt             # Tracked wallet addresses
```

## Docs

- [Wallet Fleet Analysis](docs/WALLET_FLEET_ANALYSIS.md) — 15-wallet fleet analysis of a Limitless arb operation
- [Strategy Specification](docs/STRATEGY_SPECIFICATION.md) — Reverse-engineered binary options arb bot spec
- [Retail Flow Identification](docs/Retail_Flow_Identification_and_Arbitrage.md) — QuantArb guide on identifying retail flow
