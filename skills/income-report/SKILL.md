---
name: income-report
description: Build a dividend and interest income report for any period from the user's brokerage accounts connected through SnapTrade, including fees and contributions, converted to one reporting currency. Use when the user asks about dividends, interest, passive income, "how much did I earn last year/quarter/month", fees paid, or contribution totals.
---

# Income Report

Summarize the investment income the user's accounts actually generated —
dividends, interest, fees, and contributions — over a period they care about.

## Workflow

1. **Pin down the period.** Default to a natural period from the question
   ("last year" → previous calendar year; "this year" → Jan 1 to today). If the
   user gave no period at all, use year-to-date and say so.
2. **Call `get_income_summary`** with the period's start and end dates. It
   aggregates across every connected account and converts everything into a
   single reporting currency: dividend and interest income, fees charged, and
   contributions/deposits.
3. **Drill into specifics on request.** For questions like "which stock paid
   me the most?" or "show me the actual dividend payments", use
   `AccountInformation_getAccountTransactions` per account (get account ids from
   `AccountInformation_listAllUserAccounts` in its `accounts` array; select
   `kind=investment`). Read the `data` array and follow `pagination` to cover
   the requested period, then filter for dividend/interest transaction types.
   Use `date`, `priced_in`, and `instrument` from each transaction for its
   date, currency, and security. Attribute payments to those instruments —
   don't infer them from current holdings, which may have changed.
4. **Currency:** the summary already normalizes to one currency — state which
   one. Request a different reporting currency through `get_income_summary`
   when needed. The Portfolio server does not expose a standalone exchange-rate
   tool; keep raw transaction amounts in their reported currencies if a
   conversion is unavailable.

## Presenting the report

- Headline first: total income for the period (dividends + interest), then the
  split, then fees as the counterweight ("you earned X and paid Y in fees").
- If the user is comparing periods (e.g. "vs last year"), call
  `get_income_summary` once per period and present the delta.
- Caveat honestly: activity history depends on what each brokerage reports and
  how far back the connection has synced. If a period predates a connection,
  income from that time won't appear — say so instead of presenting a low
  number as complete.

## Boundaries

- This is a factual report, not tax guidance. You may note that dividend
  classification (eligible/qualified, return of capital, etc.) affects taxes,
  but direct the user to their broker's tax slips and a tax professional for
  filing questions.
- Never recommend buying or selling anything to change future income.
