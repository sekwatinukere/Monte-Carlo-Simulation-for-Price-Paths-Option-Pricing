# Monte-Carlo-Simulation-for-Price-Paths-Option-Pricing

Simulates asset prices with geometric Brownian motion (GBM), prices a European call and put by Monte Carlo, and compares the results with the Black-Scholes closed form.

**Stack:** Python · NumPy · Matplotlib (SciPy is used only for the normal CDF in Black-Scholes)

## What it does

| Area | Detail |
|---|---|
| Price paths | Exact GBM simulation (252 steps per year), terminal distribution checked against the theoretical lognormal |
| Pricing | Monte Carlo price with standard error and 95% confidence interval; Black-Scholes benchmark; put-call parity check |
| Convergence | Error and standard error from 100 to 1,000,000 simulations, log-log slope against the theoretical -0.5 |
| Variance reduction | Antithetic variates compared with plain Monte Carlo |
| Validation | 95% confidence-interval coverage over 1,000 repeated experiments |
| Sensitivity | Option price vs volatility (5% to 60%) and vs time to expiry (0.1 to 3 years), Monte Carlo against Black-Scholes |

## Quick start

```bash
git clone <your-repo-url>
cd mc-option-pricing
pip install -r requirements.txt
python src/mc_options.py
# custom contract:
python src/mc_options.py --S0 100 --K 105 --r 0.05 --sigma 0.2 --T 1 --seed 1
```

Outputs go to `figures/` (PNG charts) and `results/results.json`.

## Repo layout

```
src/mc_options.py   # all code
figures/            # generated charts
results/            # generated results
REPORT.md           # research report
requirements.txt
```

## Key finding

For a call with S0=100, K=105, r=5%, volatility 20%, T=1 year:

- **Black-Scholes call price: 8.0214.** Monte Carlo with 1,000,000 simulations gave **8.0248 ± 0.0259** (95% CI), so the closed-form value sits well inside the interval.
- **Standard error shrinks like 1/√N.** The fitted log-log slope was -0.473 (theory: -0.5). A 100x increase in simulations buys only 10x more precision.
- **Confidence intervals are well calibrated:** the 95% interval contained the Black-Scholes price in 95.6% of 1,000 repeated experiments.
- **Antithetic variates** cut variance by about 1.5x on average at no extra cost.
- **Sensitivity:** call price rises almost linearly with volatility (about 0.40 per volatility point at the base case) and rises concavely with time to expiry. Monte Carlo tracked Black-Scholes across the whole range, within statistical noise.

Full details in `REPORT.md`.

## Caveats

- GBM assumes constant volatility and lognormal prices. Real markets show volatility smiles, jumps and fat tails.
- For a plain European option the closed form is exact and instant. Monte Carlo is used here to validate the method, which matters for payoffs with no closed form (path-dependent or multi-asset options).
- No dividends, transaction costs or early exercise. Educational project, not investment advice.
