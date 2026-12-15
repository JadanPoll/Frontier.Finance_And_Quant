# Market exchange simulator — first demonstration

## Outcome
A browser-accessible exchange with inspectable orders, fills, book depth, inventories and P&L. Manipulate order flow and see when a market maker earns a spread and when losses overwhelm it. Avoid building a brokerage or connecting live orders.

## Work backward
- Study [ABIDES](https://github.com/abides-sim/abides) for event scheduling and agents, and [Nasdaq specifications](https://www.nasdaqtrader.com/Trader.aspx?id=TechnicalSpecs) for actual interface semantics.
- Establish integer tick prices and quantities, price-time priority, limit and market orders, partial fills, cancellations and explicit rejection.
- Record an ordered event log sufficient to replay book state; account for cash, inventory, transaction costs and marked P&L.
- Add seeded order-flow agents and a market maker, then a controllable informed-flow model.
- Expose book depth, tape, inventories and P&L in one interactive page; pause, step, reset and export event log. No dependencies on live credentials.

## Experiments that matter
1. Replay competing orders at equal prices with partial fills and cancellation; compare all state transitions with a hand-worked reference and, where semantics match, an existing engine.
2. Keep arrival process and volatility fixed while increasing informed participation. Does spread capture survive adverse selection? Compare multiple seeds and report distributions.
3. Keep signal fixed while changing order size and available depth. Separate predicted midprice returns from executable returns.
4. Introduce message gaps in replay. Can the consumer detect an invalid book and recover without silently trading on stale state?

Synthetic experiments establish mechanisms, not expected real-world profitability. A later historical replay requires licensed data and a defensible model of queue position; replay alone cannot reveal counterfactual market impact.

## Scope
Begin with a single instrument and a deterministic matching engine. Add competing venues, latency and hardware only when the current experiment needs them. Implementation and experiments are pending.
