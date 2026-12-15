# How does a market actually work?

## How can a market maker earn without predicting price direction?

Imagine a dealer posting a bid of $99.99 and ask of $100.01. If someone sells one share to the dealer at the bid and another buys it at the ask, the dealer earns two cents before costs. The dealer supplies immediacy: both counterparties need not arrive together.

But suppose only sellers arrive. The dealer accumulates inventory, and the next fair price is $99.80. The spread is dwarfed by the inventory loss. Worse, sellers may know something the dealer does not (adverse selection). A spread is compensation for risks and costs, not free money.

A dealer can adjust quotes to encourage inventory-reducing trades, widen spreads when uncertain, hedge using correlated instruments, or reduce participation. Each changes the probability of trading as well as the expected outcome.

**Investigate next:** How do inventory-sensitive quotes differ from information-sensitive quotes? Can we distinguish these mechanisms using only order-book observations? What happens if competitors quote narrower spreads?

## Why does selling move the price?

Suppose the bids are 100 shares at $100, 200 at $99.99 and 500 at $99.95. A market sell of 250 shares consumes the first two levels: the volume-weighted execution price is $99.994, while the best remaining bid is $99.99. The transaction price, best quote and economic estimate of value are distinct.

This mechanical impact does not tell us whether the subsequent price change is permanent. Other traders can replenish bids, withdraw orders or update their valuations. Distinguishing mechanical consumption from information-driven repricing needs an observation over time, preferably with controls.

## Why can exchanges disagree on price?

Separate order books receive different orders at different times. Arbitrage can narrow differences, but fees, communication delays, funding constraints and execution uncertainty limit it. A displayed difference is not automatically realizable profit.

## What can we reproduce?
Implement price-time matching, cancellation and partial fills. Compare a market maker facing balanced random flow against one facing informed flow. Observe inventory, realized and marked P&L, fill rates and spread; vary volatility and competing quotes independently.

References for deeper investigation: Larry Harris, *Trading and Exchanges*; [Nasdaq technical specifications](https://www.nasdaqtrader.com/Trader.aspx?id=TechnicalSpecs); [ABIDES](https://github.com/abides-sim/abides). Examples above are illustrative, not measurements of real markets.
