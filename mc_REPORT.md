# Monte Carlo Pricing of a European Option vs Black-Scholes

**Project:** Monte Carlo Simulation for Price Paths & Option Pricing
**Stack:** Python, NumPy, Matplotlib
**Setup:** S0 = 100, strike K = 105, risk-free rate r = 5%, volatility sigma = 20%, expiry T = 1 year. Random seed 42. All figures below were produced by `python src/mc_options.py`.

## 1. Question

Can a Monte Carlo simulation of geometric Brownian motion reproduce the Black-Scholes price of a European option? How fast does it converge as the number of simulations grows, and how does it behave as volatility and time to expiry change?

## 2. Method

**Price model.** Under the risk-neutral measure, GBM has the exact solution

S_T = S0 · exp((r − σ²/2)·T + σ·√T·Z), with Z ~ N(0,1).

Because the solution is exact, there is no time-discretisation error. Full 252-step paths are simulated only for visualisation.

**Monte Carlo price.** For N draws, the call price is the discounted average payoff e^(−rT)·max(S_T − K, 0). The standard error is the sample standard deviation of discounted payoffs divided by √N, and the 95% confidence interval is the estimate ± 1.96 standard errors.

**Benchmark.** The Black-Scholes formula for calls and puts, plus a put-call parity check.

**Variance reduction.** Antithetic variates: each draw Z is paired with −Z and the pair payoffs are averaged.

**Experiments.**
1. Convergence for N from 100 to 1,000,000 (20 log-spaced values).
2. Coverage test: 1,000 repeated experiments at N = 10,000, counting how often the 95% interval contains the Black-Scholes price.
3. Sensitivity to volatility (12 values, 5% to 60%) and to time to expiry (12 values, 0.1 to 3 years), each at N = 200,000.

## 3. Results

### 3.1 Price paths

![GBM paths](figures/01_gbm_paths.png)

![Terminal distribution](figures/02_terminal_distribution.png)

The simulated terminal prices match the theoretical lognormal density, which confirms the simulator is correct before any option is priced.

### 3.2 Pricing accuracy

| | Black-Scholes | Monte Carlo (N = 1,000,000) | 95% CI half-width |
|---|---|---|---|
| Call | 8.0214 | 8.0248 | ±0.0259 |
| Put | 7.9004 | 7.8882 | ±0.0203 |

Both Black-Scholes values lie inside the Monte Carlo confidence intervals. Put-call parity holds exactly for the closed-form prices (residual 0).

### 3.3 Convergence

| N | MC call price | Standard error | Absolute error | Antithetic SE |
|---|---|---|---|---|
| 100 | 4.7688 | 0.7454 | 3.2526 | 1.1260 |
| 695 | 6.9969 | 0.4870 | 1.0244 | 0.3847 |
| 4,832 | 8.1009 | 0.1937 | 0.0795 | 0.1566 |
| 33,598 | 8.0508 | 0.0723 | 0.0294 | 0.0575 |
| 233,572 | 8.0318 | 0.0273 | 0.0104 | 0.0218 |
| 1,000,000 | 8.0348 | 0.0132 | 0.0134 | 0.0105 |

![Convergence](figures/03_convergence.png)

- **Rate.** The fitted log-log slope of standard error against N was **-0.473**, close to the theoretical -0.5. Error falls as 1/√N, so each extra digit of accuracy costs 100 times more simulations.
- **Single-run error is noisy.** The absolute error of one run does not fall smoothly (it is a random quantity about the size of the standard error). The 1,000,000-simulation row above differs slightly from the 8.0248 in Section 3.2 because it is a separate set of random draws.
- **Small samples.** At N = 100 the estimate was 4.4 standard errors from the true value. Most paths expire worthless, so payoffs are highly skewed and the normal-approximation confidence interval is unreliable with few simulations.
- **Antithetic variates.** The average variance reduction was about **1.47x**, equal to roughly an 18% smaller standard error at the same N (0.0105 vs 0.0132 at N = 1,000,000). At very small N it did not help in this run, which is consistent with random variation.
- **Coverage.** The 95% interval contained the Black-Scholes price in **95.6%** of 1,000 repeated experiments (N = 10,000), so the standard errors are trustworthy at moderate N.

### 3.4 Sensitivity

![Sensitivity](figures/04_sensitivity.png)

**Volatility.** The call price rose from about 2.05 at 5% volatility to about 23.6 at 60%, nearly linearly. At the base case the Black-Scholes vega is about 40 per unit of volatility (about 0.40 per volatility point), calculated analytically. Monte Carlo followed Black-Scholes across the range. Nine of 12 points fell inside their 95% interval and three fell outside (at 20%, 50% and 60%). That looked high, so the experiment was repeated with 100 different seeds: 4.0% of 1,200 points fell outside, in line with the expected 5%. The three misses were chance.

**Time to expiry.** The Black-Scholes call price rose from 0.94 at 0.1 years to 18.45 at 3 years, with diminishing increments (about +2.5 per 0.26 years early on, about +1.3 later). More time gives more chance of finishing in the money, but the benefit grows more slowly than linearly. All 12 Monte Carlo estimates were inside their 95% intervals.

## 4. Discussion

1. **The method works.** With enough simulations Monte Carlo reproduces Black-Scholes within its own stated uncertainty, and the uncertainty estimates are well calibrated.
2. **Precision is expensive.** Error scales as 1/√N, so halving it requires four times the simulations. Variance reduction (antithetic variates here, control variates and others elsewhere) is often a cheaper route than brute force.
3. **High volatility and out-of-the-money strikes need more paths.** Skewed payoffs make estimates noisier, so the same N gives wider intervals as volatility rises.
4. **Why bother when a closed form exists?** The Black-Scholes agreement is the validation. The same simulator extends to path-dependent options (Asian, barrier, lookback), multi-asset payoffs and other price models where no formula exists.

## 5. Limitations

- GBM assumes constant volatility, continuous paths and lognormal returns. It cannot produce a volatility smile, jumps or fat tails, so prices would differ from market quotes.
- No dividends, transaction costs, or early exercise (European options only).
- Results are for one contract (K = 105, T = 1) and one random seed. The conclusions about convergence rate and coverage are general, but individual numbers depend on the seed.
- Sensitivity runs use N = 200,000, so differences below roughly 0.1 are not distinguishable from noise.

## 6. Next steps

Control variates and quasi-random (Sobol) sequences, Greeks by finite differences and pathwise estimators, path-dependent payoffs (Asian and barrier options), stochastic volatility (Heston) and jump-diffusion models, and implied volatility comparison against market prices.

## References

- Black, F. and Scholes, M. (1973). The pricing of options and corporate liabilities.
- Glasserman, P. (2003). Monte Carlo Methods in Financial Engineering.
- Hull, J. Options, Futures, and Other Derivatives.
