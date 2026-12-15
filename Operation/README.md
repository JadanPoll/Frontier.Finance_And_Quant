# Financial engineering toolchains

| Implementation / dataset | Capability | First meaningful inspection |
|---|---|---|
| [QuantLib](https://github.com/lballabio/QuantLib) | Pricing | Trace instrument, engine, market inputs |
| [LEAN](https://github.com/QuantConnect/Lean) | Trading research | Trace event ordering and fills |
| [ABIDES](https://github.com/abides-sim/abides) | Agent-based simulation | Inspect exchange and agent communication |
| [QuickFIX](https://github.com/quickfix/quickfix) | Messaging | Decode order and execution-report lifecycle |
| [ORE](https://github.com/OpenSourceRisk/Engine) | Risk | Trace scenario to valuation change |
| [PyPortfolioOpt](https://github.com/robertmartin8/PyPortfolioOpt) | Optimization | Compare estimated versus realized risk |
| [Qlib](https://github.com/microsoft/qlib) | ML research | Inspect data splits and labels |
| [SEC EDGAR APIs](https://data.sec.gov/) | Filings | Reconstruct one company's financial history |
| [FRED](https://fred.stlouisfed.org/) | Macro data | Compare series vintages and release dates |
| [LOBSTER](https://lobsterdata.com/) | Order-book data | Reconstruct book from events (access may cost) |
| [French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html) | Factors | Reproduce a documented factor statistic |

These are leads, not installed or tested tools. Inspect licensing and data access before incorporating data. Record versions, input provenance, time availability and reproducible outputs.
