---
name: portfolio-review
description: Run a full read-only review of the user's investment portfolio across all brokerage accounts connected through SnapTrade — total value, allocation, concentration, unrealized P&L, and recent activity. Use when the user asks how their portfolio is doing, wants a portfolio snapshot, health check, allocation breakdown, or asks "what am I holding?"
---

# Portfolio Review

Produce a clear, complete picture of the user's investments using the SnapTrade
MCP tools. Everything is read-only: you can look, summarize, and explain, but
never trade or move money.

## Workflow

1. **Start with the aggregate.** Call `get_portfolio_summary` first. It rolls up
   every connected account in one call: total value, allocation by asset type
   and currency, top positions, concentration, and unrealized P&L. In clients
   that support MCP Apps it renders as an interactive card — let the card carry
   the numbers and use your text for interpretation.
2. **Check coverage.** Call `Connections_listBrokerageAuthorizations` to see
   which brokerages are connected and whether any connection is disabled or
   stale. If a connection looks broken, tell the user reconnecting may be needed
   (the `connect-brokerage` skill handles that).
3. **Drill down only where it helps.** For questions about a specific account,
   use `AccountInformation_listAllUserAccounts` to read the `accounts` array and
   select an account with `kind=investment`, then:
   - `AccountInformation_getAllAccountPositions` for holdings,
   - `AccountInformation_getUserAccountBalance` for cash and buying power,
   - `AccountInformation_getAllAccountOrders` for order history in its `orders`
     array; read each leg's `instrument` within `legs`,
   - `AccountInformation_getAccountBalanceHistory` for how the balance has
     trended over time.
4. **Convert currencies explicitly.** Multi-currency portfolios are common
   (especially CAD/USD). `get_portfolio_summary` already reports in a single
   currency; request the desired reporting currency through that summary tool.
   The Portfolio server does not expose a standalone exchange-rate tool. If
   you cannot obtain a conversion, keep currencies separate and explain the
   limitation instead of inventing a rate.

## Presenting the review

- Lead with the headline: total portfolio value and overall unrealized P&L.
- Then the shape: allocation by asset type, top holdings, and any concentration
  worth flagging (e.g. a single position over ~20% of the portfolio, or heavy
  cash drag). Flag these as observations, not instructions.
- Note data caveats: balances reflect the brokerage's last sync, and some
  brokerages omit cost basis (P&L will be partial — say so rather than guessing).

## Boundaries

- Never present the review as investment advice or a recommendation to buy,
  sell, or rebalance. Describe what the data shows; leave decisions to the user.
- If no accounts are connected yet, don't dead-end — offer to set up a
  connection (see the `connect-brokerage` skill).
