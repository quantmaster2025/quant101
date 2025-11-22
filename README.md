quant101
========

Repository to study and implement quantitative investment strategies across portfolio theory, statistical arbitrage, and market microstructure.

Table of contents
-----------------
1. Portfolio theory — covariance estimation (sample vs shrinkage such as Ledoit-Wolf), mean-variance portfolios, and risk models.
2. Time series analysis — return/volatility modeling with AR/ARIMA/GARCH, regime shifts, and signal feature construction.
3. Statistical arbitrage — pairs trading, cointegration tests, spread modeling, and execution rules.
4. Microstructure — order book signals, execution cost modeling, and slippage control.

Scope
-----
- Research notes and paper citations relevant to portfolio construction, stat arb, and microstructure.
- Implementations in Python, C++, and other tools/scripts for portfolio rebalancing.
- Experiments comparing estimators, trading rules, and execution tactics.

Planned layout
--------------
- `notes/` — literature reviews, derivations, and experiment logs.
- `python/` — Python prototypes and notebooks.
- `src/` — shared libraries or utilities (C++, Python packages, or other languages).
- `data/` — small sample datasets or links/instructions for larger data.
- `results/` — saved metrics, plots, and configuration files.

Getting started
---------------
1. Create a Python environment and install core libraries (e.g., numpy, pandas, scipy, scikit-learn, cvxpy).
2. Add research PDFs or summaries under `notes/`.
3. Begin with a covariance estimation module (e.g., sample vs shrinkage like Ledoit-Wolf) and a simple mean-variance portfolio to validate the pipeline.

Immediate roadmap
-----------------
- Portfolio theory: baseline sample covariance vs shrinkage estimator and mean-variance allocation.
- Time series analysis: return/volatility forecasts with AR/ARIMA/GARCH baselines to feed downstream models.
- Statistical arbitrage: basic pairs selection and spread modeling for a small equity universe.
- Microstructure: track execution cost/slippage assumptions for backtests and simulations.
