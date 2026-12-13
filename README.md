# Yield-Enhanced Spot–Perpetual Basis Trading

**Author:** Aleksei Annenkov

## Overview

This research project extends dynamic collateral control for spot–perpetual basis trading by allocating part of the spot ETH position to yield-generating DeFi protocols while maintaining a liquid reserve. The model accounts for liquidation risk, withdrawal delays, funding, transaction costs, and additional yield.

## Main results

Annualized net returns in two historical out-of-sample periods:

| Strategy | 2025 H2 | 2026 H1 |
| --- | ---: | ---: |
| Original dynamic basis strategy | 8.23% | 2.54% |
| Yield-enhanced Lido (DEX), frozen parameters | 10.10% | 4.38% |
| Historical Aave USDC lending | — | 3.28% |

The ETH protocol APYs and withdrawal delays are fixed scenario assumptions. The Aave USDC comparator uses historical rates. Long withdrawal delays can lead to risk violations or liquidation. The Fractal-DeFi replay passed the runtime smoke test and historical parity checks for comparable completed runs.

## Repository structure

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── basis_trading_grid_search.ipynb
├── basis_trading_validation.ipynb
├── basis_trading_fractal.ipynb
├── basis_data/
├── basis_results/
├── basis_validation_results/
├── fractal_results/
└── report/
    ├── paper.pdf
    └── paper.tex
```

## Reproduction

Use **Python 3.12** and **Fractal-DeFi v1.3.2**. From the repository root:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name yield-basis --display-name "Python 3.12 (Yield Basis)"
python -m jupyter notebook
```

Select the registered kernel and run all three notebooks in order, from the repository root:

1. `basis_trading_grid_search.ipynb` — calibration, alpha/beta optimization, 2025 H2 backtest, sensitivity analysis (`RUN_SENSITIVITY=True`).
2. `basis_trading_validation.ipynb` — frozen, walk-forward and robust parameter selection; 2026 H1 validation, stress scenarios and USDC lending baselines.
3. `basis_trading_fractal.ipynb` — Fractal-DeFi portfolio replay, parity checks and native `SimpleLendingEntity` comparison. The full replay uses `basis_validation_results/selected_parameters.csv`; parity comparison uses `basis_validation_results/nominal_validation.csv`.

The notebooks share `basis_data/` and use the result folders listed above. Use the corrected, executed notebook versions. The installation cell in the Fractal notebook is unnecessary after installing `requirements.txt`; keep the pinned Fractal version. No trading account or private keys are required.

For exact environment reproduction, an optional lock file can be generated from the working environment using `python -m pip freeze > requirements-lock.txt` (inspect it for local paths before committing).

## Data sources

- [Binance](https://www.binance.com/) — hourly ETH/USDT OHLC.
- [Hyperliquid](https://hyperliquid.xyz/) — hourly ETH perpetual funding.
- [DefiLlama](https://defillama.com/yields/pool/aa70268e-4b52-42bf-a116-608b370f9501) — historical Aave V3 Ethereum USDC APY.

The notebooks can use local cached data. Inspect the exported funding-imputation records. If historical lending data are unavailable through the API, use the notebook's `STABLE_CSV` option with `date,apy_pct` columns. Fixed-rate lending controls are synthetic. Publish cached data only if redistribution is permitted by the relevant data-source terms.

## Paper

[Read the paper (PDF)](report/paper.pdf). The self-contained LaTeX source is `report/paper.tex`. Compile it from the `report/` directory using `pdflatex paper.tex` twice (a standard TeX Live installation with TikZ is required).

## References and framework

- Krestenko et al., [Dynamic Collateral Control for Permissionless Spot–Perpetual Basis Trading](https://arxiv.org/abs/2605.05089).
- [Fractal-DeFi](https://github.com/Logarithm-Labs/fractal-defi), v1.3.2.

## Limitations

The model assumes identical spot and perpetual prices, fixed ETH protocol yields, predefined withdrawal delays and simplified execution costs. Depegging, slashing and smart-contract losses are not explicitly modeled. The custom Fractal entity represents the aggregate portfolio model, not native accounting for each ETH protocol. Full stress-test results are provided by the validation notebook's exports; conclusions in the paper are limited to the reported experiments.
