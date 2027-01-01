# Token

Two independent workstreams live in this repository:

1. **[Quantum methods for trading](#quantum-methods-for-trading)** — `quantum/`
2. **[Canada tax system data (2026)](#canada-tax-system-data-2026)** — `data/`, `docs/`, `examples/`

---

# Quantum methods for trading

A working, tested implementation of the four applications where quantum
mechanics has a defensible role in finance — with the classical baseline printed
beside every result.

```bash
python3 -m quantum demo                 # everything, end to end
python3 -m quantum portfolio --cardinality 4 --solver simulated_bifurcation
python3 -m quantum price --spot 100 --strike 105 --volatility 0.2
python3 -m quantum risk --confidence 0.95
python3 -m quantum arbitrage --fee 0.0005
python3 -m quantum benchmark --vars 10 --trials 10
```

Requires **numpy only**. No Qiskit, no Cirq, no cloud account — the statevector
simulator, Grover operator and amplitude estimation are implemented from the
postulates up in `quantum/statevector.py` and `quantum/amplitude.py`.

## Download and run it on your computer

The standalone app needs nothing installed: Python and numpy are inside.
Download the zip for your system from the
[desktop-latest release](https://github.com/Yunanomouse/Token/releases/tag/desktop-latest),
unzip it, and double-click:

| System | Zip | Double-click |
|---|---|---|
| Windows (installer) | `Quantum Trading Setup.exe` | the installer, once; then Quantum Trading in the Start menu |
| Windows (no install) | `quantum-trading-windows-x64.zip` | `Quantum Trading.exe` |
| Mac (Apple Silicon) | `quantum-trading-macos-arm64.zip` | `Open Quantum Trading.command` (right-click > Open the first time) |
| Mac (Intel) | `quantum-trading-macos-x64.zip` | same |
| Linux | `quantum-trading-linux-x64.zip` | `Quantum Trading` |

A terminal window opens (the engine) and the dashboard opens in the browser.
The same program runs every command-line engine command, e.g.
`"Quantum Trading" live --replay data/prices/us_equities_1989_2018.csv ...`.
`README.txt` in the zip has the details.  The release is rebuilt by the
**desktop app** workflow on every push that changes the app;
`python packaging/build.py` builds it locally for the machine you are on.

## Paper Trading (buy and sell by hand)

A Windows program (install **Paper Trading Setup.exe** from the
[paper-trading-latest release](https://github.com/Yunanomouse/Token/releases/tag/paper-trading-latest),
or double-click `Paper Trading.bat` to run it from source) for placing market,
limit and stop orders yourself with pretend money, on delayed Yahoo prices or
made-up demo prices, in its own window. No broker is connected. It lives on its own in [`paper_trading/`](paper_trading/) and needs
nothing from the rest of this project. Guide: **[paper_trading/README.md](paper_trading/README.md)**.

## What it does

| Module | Application | Status today |
|---|---|---|
| `quantum/portfolio.py` | Cardinality, lot-size and sector-cap constrained optimisation → QUBO | Strongest case |
| `quantum/risk.py` | VaR / CVaR by amplitude estimation | Proven theory, hardware-limited |
| `quantum/pricing.py` | European and multi-asset basket options | Same |
| `quantum/arbitrage.py` | Cyclic arbitrage as an Ising ground state | Deployable now, quantum-*inspired* |

Six solvers consume the same `QUBO`: `exact` (proves the optimum below ~22
variables), `simulated_annealing`, `simulated_bifurcation` (the Toshiba SQBM+
algorithm — quantum-derived, runs on classical silicon), `qaoa` on the built-in
simulator, `subspace_qaoa` (constraint-preserving, smallest state space), and
`grover` (Grover adaptive search over the feasible set).

## Verified results

- **Portfolio** — all four solvers match the `C(n,K)`-exhaustive proven optimum.
- **Amplitude estimation** — the Grover rotation law `P = sin²((2k+1)θ)` holds
  exactly; MLAE reaches 1.3×10⁻⁴ error where classical Monte Carlo at the same
  shot count gives 9.5×10⁻³.
- **Pricing** — within **0.03%** of Black–Scholes; put-call parity exact.
- **Risk** — VaR matches the exact quantile at 90/95/99% confidence.
- **Arbitrage** — no false positives on an arbitrage-free market; planted
  mispricings recovered; opportunities correctly vanish once fees are applied.

- **Out of sample** — walk-forward on eight assets over six years: the
  cardinality optimiser's in-sample Sharpe of 0.91 realises 0.19, and nothing
  beats equal weight with |t| > 2. The solver reaches the true optimum at every
  rebalance; the optimum is what does not hold up.
- **Under noise** — the amplitude-estimation speedup survives depolarising
  error up to ε ≈ 1e-4 per gate on the smallest pricing circuit, then falls off
  a cliff to an estimate of ½. Current hardware sits an order of magnitude above
  that.
- **On hardware** — every circuit exports to OpenQASM 3 and round-trips through
  the simulator at 1e-15; the 4-qubit call with two Grover powers is 1,036
  gates, 928 of them two-qubit.

- **On real prices** — 17 US names, 2006–2018: the cardinality optimiser
  returned 23.3% a year against 11.1% for equal weight (t = +2.14), with the
  in-sample Sharpe of 2.05 realising 1.06. The universe was picked in 2018,
  so treat the excess as an upper bound.
- **On a certified benchmark** — QOBLIB's smallest portfolio instance (710
  variables, Gurobi-proven optimum): simulated annealing reaches a sixth of the
  optimum, simulated bifurcation never reaches feasibility. The first test at
  scale, and the heuristics do not pass it.
- **Against published hardware** — Quantinuum Helios and IBM Nighthawk and
  Heron r3 all lose to classical Monte Carlo on the smallest pricing
  circuit; only IonQ's two-qubit 99.99% lab demonstration clears the bar,
  narrowly and not on every seed (9 of 12).

- **As a program** — `python3 -m quantum live` runs the optimiser as a
  restart-safe loop over a replayed or tailed price CSV with a paper broker,
  per-name and turnover caps, and a drawdown kill switch. `--live` refuses to
  run until you supply a broker adapter in code.

- **In the browser, nothing to install** — `web/quantum-trading.html` is the
  same engine ported to JavaScript with 12 years of prices for 17 stocks built
  in; it matches the Python engine to the cent (tested). Open the file, or the
  published copy, and press Start.
- **Live, on GitHub** — `.github/workflows/live-bot.yml` runs the paper bot
  after every US close on real prices (Financial Modeling Prep or Twelve Data with free keys, Yahoo and Stooq as fallbacks; one source per run) and commits its
  state to `live/`. The web page's **Live bot** tab shows that state and
  re-runs the same engine in the browser to confirm it lands on the same
  number. See [live/README.md](live/README.md).
- **On the desktop** — double-click `Quantum Trading.bat` / `quantum_trading.command`
  / `quantum-trading.desktop` (or `python3 -m quantum desktop`) for a local
  point-and-click dashboard: watch the engine trade through history at any
  speed, tail a CSV live, set every risk limit, stop, reset, and clear the
  kill switch. Paper only, loopback only.

241 tests, run in CI on Python 3.10–3.12: `python3 -m pytest tests -q`

## Memory

Simulating `n` qubits costs `2ⁿ` amplitudes and nothing changes that — but a
large avoidable constant sat on top. Profiling found three hotspots; all are
measured, and no numerical result changed.

| Hotspot | Before | After | Gain |
|---|---|---|---|
| `energies_all` (n=16) | 18.9 MB | 1.05 MB | **18×**, 42× faster |
| Statevector, `complex64` (n=20) | 50 MB | 17 MB | **3×** |
| Distribution loading (n=12) | 4095 ops | 12 ops | **11×**, 30× faster |

The one that changes the asymptotics is **constraint-preserving subspaces**. A
cardinality mandate is normally a soft penalty; an XY mixer started from a Dicke
state simply cannot leave the feasible set, so the register carries only the
`C(n,K)` valid portfolios:

| n | K | full 2ⁿ | C(n,K) | saving |
|---|---|---|---|---|
| 20 | 5 | 1,048,576 | 15,504 | 68× |
| 32 | 4 | 4,294,967,296 | 35,960 | **119,437×** |

Verified exact against a full-register simulation to `1.3×10⁻¹⁵` with zero
leakage, and *more* accurate than the penalty formulation — 25/25 proven optima
against 18/25 at K=5.

Two well-known techniques were measured and rejected: **light cones** need a
sparse coupling graph, and **MPS** loses below ~24 qubits and saturates its bond
dimension on dense couplings. The light-cone case, and `quantum/locality.py`
ships the measurement that shows why: a covariance matrix couples every asset to
every other, so the coupling graph is complete (density 0.92–1.00) and the
radius-1 cone is already the whole problem.

`python3 -m quantum memory` prints every limit for your own configuration.

## What it will not do

Predict prices, generate signals, or make money on a day trade. Nothing here
runs faster than its classical equivalent on current hardware, and the module
docstrings say exactly where each limit bites — the `O(2ⁿ)` input problem,
circuit depth, and the ~six-order-of-magnitude latency gap that rules gate-based
hardware out of high-frequency execution.

Three findings from building it that are easy to get wrong:

- **Penalty weights must scale as `1/c_min²`** against the constraint's own
  coefficients. With portfolio weights near 0.05, the naive choice
  under-penalises by ~400× and the solver silently ignores its budget.
- **Option-price convergence is limited by domain truncation, not resolution.**
  At `n_sigma=3` the error plateaus at ~0.10 from 5 qubits to 8; at `n_sigma=5`
  the same sweep converges to 5×10⁻⁴.
- **The payoff linearisation bias is systematic and scales as `c²`**, so more
  shots cannot remove it — but Richardson extrapolation cancels it exactly
  (335× improvement at `c=0.25`).

Full write-up, including the two solver bugs found by testing against proven
optima and the out-of-sample, noise and export results:
**[docs/quantum_trading.md](docs/quantum_trading.md)**.

```bash
pip install -e ".[test]"
python3 -m quantum backtest --assets 8 --days 1512   # walk-forward vs equal weight
python3 -m quantum noise --trials 6                  # gate-error threshold sweep
python3 -m quantum export --qubits 4 --powers 2 -o call.qasm
python3 -m quantum backtest --csv data/prices/us_equities_1989_2018.csv   # real prices
python3 -m quantum qoblib --risk-weight l0                                 # certified benchmark
python3 -m quantum noise --hardware                                        # published error rates
python3 -m quantum live --replay data/prices/us_equities_1989_2018.csv \
    --tickers AAPL,XOM,JPM,WMT,PFE --start 2010-01-01                      # paper engine on history
python3 -m quantum live --config live.json --feed prices.csv               # tail a CSV, live
python3 -m quantum desktop                                                 # the clickable dashboard
```

Datasets and their licences: [data/README.md](data/README.md).
Worked walkthrough: `python3 examples/quantum_trading_demo.py`.

---

# Canada Tax System Data (2026)

Machine-readable dataset of Canada's tax system for the **2026 tax year**: personal income tax for all 14 jurisdictions (federal + 10 provinces + 3 territories), payroll contributions, sales taxes, corporate income tax, and key credits/limits.

## Contents

| File | What it covers |
|---|---|
| `data/json/personal_income_tax_2026.json` | Federal + provincial/territorial brackets, rates, basic personal amounts, Ontario surtax & health premium, indexation factors |
| `data/json/payroll_contributions_2026.json` | CPP/CPP2, QPP/QPP2, EI (federal & Quebec), QPIP rates and maximums |
| `data/json/sales_tax_2026.json` | GST, HST, PST/RST/QST rates by province |
| `data/json/corporate_income_tax_2026.json` | Federal + provincial general and small-business rates and limits |
| `data/json/credits_and_limits_2026.json` | TFSA/RRSP/FHSA limits, OAS clawback, capital gains inclusion, Quebec abatement |
| `data/csv/*.csv` | Flat CSV exports of the above, generated by `scripts/generate_csv.py` |
| `examples/income_tax_calculator.py` | Working demo: estimates total 2026 tax + payroll deductions for any income and province |
| `examples/trader_scenario_comparison.py` | Compares sole-proprietor / max-RRSP / CCPC outcomes for full-time trading income |
| `docs/trader_taxation.md` | How Canada taxes active ("scalp") trading and the legitimate levers to reduce it |
| `docs/incorporation_checklist.md` | Step-by-step checklist for moving personal trading into a corporate brokerage account |
| `web/` | Browser calculator: personal tax estimate, all-jurisdiction comparison, sales/corporate/limits reference |
| `scripts/verify_web_parity.mjs` | Checks the browser engine against `income_tax_calculator.py` figure by figure |

## Quick start

```bash
# Estimate taxes for $90,000 in Ontario
python3 examples/income_tax_calculator.py 90000 ON

# Regenerate the CSVs after editing the JSON
python3 scripts/generate_csv.py
```

### Web calculator

The same estimate in the browser, plus a side-by-side comparison of all 14
jurisdictions at your income. It reads the JSON directly, so there is no build
step and no dependencies.

```bash
python3 -m http.server 8000    # from the repository root
# then open http://localhost:8000/web/
```

Serve it rather than opening `web/index.html` with `file://`, which blocks the
fetch of `data/json/`. State lives in the URL, so
`?income=140000&province=BC` is shareable.

The tax math lives in `web/tax.js` and mirrors `examples/income_tax_calculator.py`
line for line. To prove the two agree:

```bash
node scripts/verify_web_parity.mjs
```

That compares federal tax, provincial tax, total deductions and take-home across
every jurisdiction at 11 income levels and fails if any figure drifts by more
than a cent. Re-run it after editing either implementation.

All JSON files are plain UTF-8 with no dependencies; rates are decimals (0.14 = 14%), amounts are CAD, and bracket `up_to: null` means no upper bound.

## Data provenance

Collected 2026-08-18. The execution environment could not reach canada.ca or provincial government sites directly, so figures were gathered via web search from tax-reference publishers (TaxTips.ca, KPMG/EY/BDO tax tables, Wealthsimple, provincial budget analyses, CRA announcements as reported) and **cross-verified two ways**:

1. Independent confirmation of headline figures across multiple sources.
2. Arithmetic check against known 2025 statutory values × each jurisdiction's confirmed 2026 indexation factor (federal 2.0%, BC 2.2%, ON 1.9%, QC 2.05%, NS 1.6%, MB 1.2%, NL 1.1%, PE 1.8%, most others 2.0%).

Fields that could only be computed (not independently confirmed) are flagged in per-jurisdiction `notes`, e.g. some upper-bracket thresholds and several provincial BPAs. PEI's 2026 BPA is left `null` rather than guessed. Nunavut's middle threshold differs by $1 between sources ($111,601 vs $111,602).

### Notable 2025–2026 changes captured

- Federal bottom rate cut to **14%** (first full year in 2026)
- Alberta's new **8% bracket** on the first $61,200
- BC's bottom rate raised to **5.6%** (Budget 2026); BC indexation paused 2027–2030
- Nova Scotia HST cut to **14%** (April 2025)
- CPP YMPE **$74,600** / YAMPE **$85,000**; QPP first-tier rate reduced to **6.30%**
- EI employee rate **1.63%** on MIE of $68,900 (Quebec 1.30%)
- ON & QC small-business corporate rates dropping 3.2% → 2.2% (mid-2026 effective dates)
- Capital gains inclusion rate remains **50%** (2024 proposal cancelled); consumer carbon price ended April 2025

## Canonical sources (verify before filing)

- CRA — [current-year tax rates and brackets](https://www.canada.ca/en/revenue-agency/services/tax/individuals/tax-rates-brackets/current-year.html)
- CRA — [CPP contribution rates, maximums and exemptions](https://www.canada.ca/en/revenue-agency/services/tax/businesses/topics/payroll/payroll-deductions-contributions/canada-pension-plan-cpp/cpp-contribution-rates-maximums-exemptions.html)
- ESDC — [EI premium rates](https://www.canada.ca/en/employment-social-development/programs/ei/ei-list/reports/premium-rates.html)
- CRA — [GST/HST rates](https://www.canada.ca/en/revenue-agency/services/tax/businesses/topics/gst-hst-businesses/charge-collect-which-rate.html)
- [Revenu Québec](https://www.revenuquebec.ca/en/) (Quebec income tax, QPP, QPIP)
- [TaxTips.ca](https://www.taxtips.ca/marginal-tax-rates-in-canada.htm) (comprehensive independent reference)

## Disclaimer

This dataset is for information and software-development purposes only and is **not tax advice**. Tax law changes through the year via federal and provincial budgets. Verify against CRA / Revenu Québec / provincial finance departments before relying on any figure for filing or payroll.
