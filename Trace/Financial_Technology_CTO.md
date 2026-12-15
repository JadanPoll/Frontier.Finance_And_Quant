# Financial technology CTO

A CTO's technical decisions are inseparable from the institution's financial obligations. The CTO of an exchange, broker, bank and market maker may face radically different constraints.

| Environment | Consequential architecture question |
|---|---|
| Exchange | Can matching remain deterministic and recoverable during bursts and failover? |
| Market maker | Which latency reductions change fill probability enough to justify hardware cost? |
| Broker | How are customer positions reconciled across execution, custody and settlement? |
| Bank | Can critical payment operations survive partial infrastructure failure? |

## Reference leads
- [Nasdaq technical specifications](https://www.nasdaqtrader.com/Trader.aspx?id=TechnicalSpecs): observable interfaces, not private architecture.
- [Jane Street Tech Blog](https://blog.janestreet.com/): public engineering decisions.
- [LMAX Disruptor](https://github.com/LMAX-Exchange/disruptor): inspect concurrency abstractions.
- [SEC EDGAR](https://www.sec.gov/edgar/search/): operational risk disclosures in relevant public-company filings.

Find recordings of actual technical reviews and incident postmortems; identify evidence timestamps before assigning competence claims.

## Competence probe
A feed handler processes 100,000 messages per second on average but loses messages during bursts. Decide whether to optimize the parser, redesign queueing, add hardware, or change recovery. Specify how to distinguish packet loss from consumer backlog, and what a missed sequence number does to book correctness. Estimate tail latency, not just average throughput. Then explain the decision to risk, operations and finance stakeholders.

Cross-project: [FPGA/ASIC research](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs), [Operating Systems](https://github.com/JadanPoll/Trace.Operating_Systems).
