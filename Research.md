# Finance and quantitative engineering — research landscape

Finance encompasses monetary institutions, allocation of capital, financial contracts, market design, risk transfer and the infrastructure that makes these possible. Quantitative finance is one territory, not the whole map.

| Territory | Institutional or primary-source entry point | Investigation |
|---|---|---|
| Money and banking | [Bank of England: money creation](https://www.bankofengland.co.uk/quarterly-bulletin/2014/q1/money-creation-in-the-modern-economy), [FRED](https://fred.stlouisfed.org/) | What constrains a bank's ability to create deposits? |
| Corporate finance | [SEC EDGAR](https://www.sec.gov/edgar/search/), [Damodaran](https://pages.stern.nyu.edu/~adamodar/) | How can earnings rise while cash runs out? |
| Markets | [Nasdaq technical specifications](https://www.nasdaqtrader.com/Trader.aspx?id=TechnicalSpecs), [CME education](https://www.cmegroup.com/education.html) | How do matching and clearing make transactions possible? |
| Asset management | [Kenneth French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html) | When does apparent diversification conceal common exposures? |
| Derivatives | [QuantLib](https://github.com/lballabio/QuantLib), [OCC](https://www.theocc.com/) | Why can dynamic replication fail in practice? |
| Systemic risk | [BIS](https://www.bis.org/), [Financial Crisis Inquiry Commission report](https://www.govinfo.gov/content/pkg/GPO-FCIC/pdf/GPO-FCIC.pdf) | How do individually rational actions amplify collective fragility? |
| Quant and technology | [Jane Street](https://www.janestreet.com/), [ABIDES](https://github.com/abides-sim/abides) | What connects signal quality, execution, latency and risk? |
| Professional competence | [FINRA qualifications](https://www.finra.org/registration-exams-ce/qualification-exams) | What is codified versus learned on the job? |

Explore [Trace](Trace/README.md), [Investigations](Investigations/README.md), [Operation](Operation/README.md), and [Projects](Projects/README.md). Sources are research leads, not claims of completed inspection. The first proposed engineering demonstration is an [exchange simulator](Projects/Market_Exchange/README.md).

---

## Preserved earlier quantitative research survey

# Quantitative research and market simulation — research landscape

Initial survey, 2026-12-04. Empty repository; provisional scope: reproducible quantitative finance experiments and market mechanisms, not trading recommendations. Use historical or simulated data before considering any live system.

## 1. Research, working implementations and knowledge ecosystems

| Source | What to investigate |
|---|---|
| [Jane Street open-source repositories](https://github.com/janestreet) | Research the engineering infrastructure behind quantitative trading: OCaml tooling, performance engineering, programming abstractions and public research artifacts; distinguish released software from proprietary trading systems. |
| [ABIDES](https://github.com/abides-sim/abides) | Agent-based market and exchange simulation. |
| [LEAN](https://github.com/QuantConnect/Lean) | Backtesting and strategy execution engine. |
| [vectorbt](https://github.com/polakowo/vectorbt) | Vectorized strategy evaluation. |
| [LOBSTER](https://lobsterdata.com/) | Limit-order-book datasets and reconstruction. |
| [The Probability of Backtest Overfitting](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2326253) | Selection bias from testing many strategies. |
| [Kenneth French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html) | Factor returns and research benchmarks. |

These are research entry points, not claims that every implementation has been inspected or reproduced. Pin versions and read primary sources before relying on specific results.

## 2. Investigation possibility landscape

| Territory | Generative question |
|---|---|
| Execution | Why can a strategy that looks profitable at midprices lose money when executed through an order book? |
| Information | Can a signal retain predictive value after realistic delays and the cost of obtaining the data? |
| Validation | How often can an apparently exceptional strategy arise from searching thousands of meaningless rules? |
| Regimes | What changes in liquidity or volatility make a previously stable signal cease to work? |
| Market impact | How does increasing order size change the return of a strategy even when its predictions remain identical? |
| Portfolio | How can apparently diversified strategies become exposed to the same hidden factor? |

## 3. First discriminating experiment

Run a simple historical signal against a no-skill baseline with chronological holdout, explicit fees, slippage and sensitivity to data timing; report uncertainty and failed variants. No live orders or claims of expected profits.

## 4. How to extend this research

Start from existing functioning implementations and concrete phenomena. Follow [Operational2](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operational2.md), [Operational2B](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operational2B.md) and [Operation2Bminor](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operation2Bminor.md). Record evidence, assumptions, failed alternatives and reproducible artifacts. Questions should be recognizable as belonging to this project, non-obvious and curiosity-generating; do not turn the survey into a generic topic inventory. No experiments have been executed as part of this initial survey.
