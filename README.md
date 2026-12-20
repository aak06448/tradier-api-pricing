# Tradier API pricing: is API access free, what do Lite, Pro and Pro Plus cost, and when does an upgrade actually pay for itself?

API access at Tradier costs nothing. It's included on all three plans, down to the free Lite tier, and the broker's own FAQ states plainly that it does not charge brokerage account holders for API access. The money you spend is the monthly subscription ($0, $10, or $35), plus per-trade commissions, plus the exchange, clearing, and regulatory fees attached to every fill.

That distinction matters because "API pricing" searches often land on a rate table that never says the API line item is zero. Below is the full plan table, the trade volume where each upgrade breaks even, the account fees that catch people out, and the API and sandbox limits that decide whether Tradier fits your project before price is even a factor.

> **Quick pick.** Building or testing with light trading: Lite, $0/month. Past roughly 29 stock trades or equity option contracts a month: Pro, $10/month. Index options in size, futures, or frequent assignments: Pro Plus, $35/month. 👉 [See the current plan lineup and prices](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## All three plans, side by side

Every plan includes web and mobile apps and API access. Pro and Pro Plus add the downloadable desktop app, and both waive the $30 annual IRA fee that Lite charges.

| Plan | Monthly fee | Stocks (per trade) | Equity & ETF options (per contract) | Index options (per contract) | Sign up |
| --- | --- | --- | --- | --- | --- |
| Lite | $0 | $0.35 | $0.35 | $0.35 | [Start on Lite](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| Pro | $10 | $0.00 | $0.00 | $0.35 | [Start on Pro](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| Pro Plus | $35 | $0.00 | $0.00 | $0.10 | [Start on Pro Plus](https://www.marketdata.app/marketdata/aff/go/frvpsa) |

Futures and a few account-level charges sit outside that first table:

| Plan | Micro futures (per contract) | Standard futures & futures options (per contract) | Desktop app | IRA annual fee | Assignment/exercise |
| --- | --- | --- | --- | --- | --- |
| Lite | $0.75 | $1.50 | Not included | $30/year | $9.00 |
| Pro | $0.35 | $0.75 | Included | $0.00 | $9.00 |
| Pro Plus | $0.25 | $0.50 | Included | $0.00 | $5.00 |

Two rows get misread constantly.

**Index options on Pro cost the same as on Lite.** The footnote confirms single-listed index options are $0.35 per contract on Pro and $0.10 on Pro Plus. Moving from Lite to Pro buys you nothing on index options.

**Pro Plus saves nothing on stocks or equity options.** Those are already $0.00 on Pro. The extra $25 a month has to be justified by index options, futures, or the lower assignment fee.

The subscription is billed automatically each month on the date you signed up. Every rate above is commission only, and the pricing page says so directly: standard trading, regulatory, and account fees still apply on top.

## What you pay beyond commission

Developers budgeting an automated strategy tend to model commissions and stop there. The fee schedule has more lines than that:

- Clearing: $0.0775 per contract, capped at $15 per leg
- ORF: $0.02 per contract
- SEC fee: $0.00002060 per $1 of sales
- Trade reporting and processing: $0.000054 per equivalent share
- Single-listed index option fees per contract: SPX $0.60, VIX $0.40, OEX $0.40, XEO $0.40, RUT $0.18, DJX $0.18, NDX $0.14, XSP $0.04
- TAF: listed at $0.00 for 10/1/2026 through 12/31/2026. The schedule doesn't say what applies after that date, so don't build a 2027 cost model that assumes zero.
- Inactivity: $50 a year if the account makes fewer than two trades in a year, charged on the account anniversary
- IRA: $30 a year on Lite, $0 on Pro and Pro Plus; $60 to terminate an IRA
- Outgoing ACAT transfer: $75, incoming is free
- Outgoing wire: $30 domestic, $45 international; mailed check $3
- Paper statements $6 each, paper confirms $3 each, paper tax statements $50
- Margin interest: 9.75%
- Broker-assisted trade: $10 plus the normal commission

The inactivity fee is the one to watch if you're building rather than trading. A developer who opens an account, codes against the sandbox for eight months, and places two live trades in year one avoids it. One who never places a live trade gets hit with $50 on the anniversary. Two trades a year is a low bar, but it is a bar. 👉 [Compare what each plan charges before you fund an account](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## When each upgrade pays for itself

The arithmetic is straightforward once you accept that only commission differences count.

**Pro vs Lite.** Pro costs $10 more per month and cuts stocks and equity/ETF options by $0.35 each. Divide $10 by $0.35 and you get 28.6, so 29 trades or contracts a month, in any mix, covers the fee. On Lite, 29 stock trades cost $10.15; on Pro they cost $10.00. Below that volume, Lite is cheaper.

**Pro vs Lite in an IRA.** Lite charges the $30 annual IRA fee, which works out to $2.50 a month. Add that to the $10 subscription and the effective gap is $12.50, putting break-even at about 22 trades a month.

**Pro Plus vs Pro.** The $25 gap buys $0.25 per index option contract, $4 per assignment, and lower futures rates. That's 100 index contracts a month, or 7 assignments, before the fee is covered. If you trade stocks and equity options only, Pro Plus is strictly worse than Pro at the same commission rates.

Those break-even numbers are arithmetic on Tradier's published rates, not a claim from the broker. The input rates are verifiable on the pricing page, so you can redo the division for your own mix.

## The API itself: what you get and where it stops

Production lives at `https://api.tradier.com/v1/`, the sandbox at `https://sandbox.tradier.com/v1/`. Both tokens are issued on the API Settings page of the web dashboard, one per environment, and a token sent to the wrong environment returns 401.

The token model is simple and slightly dangerous. There are no scopes. Tradier's authentication docs say individual developers don't need OAuth and that the token is full access to the account from creation, permanent until regenerated. Anyone holding it can trade. Regenerating on the settings page kills the old one, which is your only revocation lever short of contacting support.

Rate limits, counted per access token:

| Category | Production | Sandbox |
| --- | --- | --- |
| Account | 120 requests/min | 60 requests/min |
| Market data | 120 requests/min | 60 requests/min |
| Trading | 60 requests/min | 60 requests/min |

Exceeding a limit returns HTTP 400 with a Quota Violation message. Response headers carry X-Ratelimit-Allowed, X-Ratelimit-Used, X-Ratelimit-Available, and X-Ratelimit-Expiry, so a client can throttle itself instead of discovering the ceiling through errors.

Market data in production is real-time from a consolidated feed, but top of book only. Some index data runs 15 minutes delayed. Greeks update hourly, not tick by tick. If your strategy needs full depth or sub-hourly greeks, that's a design constraint to know before you write the first line.

The trading API covers stocks, ETFs, and options. Futures are not available through it. And the docs add a licensing boundary: unless you're a Tradier Partner, the APIs are intended for personal use only. No Partner status means no OAuth and no scope-based access for third-party users.

## What the sandbox can and can't test

Paper trading is genuinely useful for order plumbing and useless for anything that depends on live data.

- All sandbox market data is delayed 15 minutes, and paper orders fill against those delayed prices
- No index data, no greeks, no tick data in the sandbox
- No streaming endpoints at all. Tradier's docs state there's no delayed streaming endpoint for paper trading, so a program built around a live quote stream cannot be tested end to end here
- Rate limits are halved to 60 per minute in every category

If your system reads a WebSocket feed and reacts to it, you'll be testing that logic against production or a mock, not the sandbox. Plan for it.

## Order handling quirks worth knowing before you code

A few details from the order docs that cost debugging hours:

**Status spelling is inconsistent.** The single-order schema returns `canceled`; the order list filter spells it `cancelled` and omits `pending_cancel`. Accept both in your parser.

**There's no client order ID.** The only label you can attach is an optional `tag`, and no page states that tags are unique or that duplicates are blocked. Order lists show tags only when `includeTags=true`, cover the current day's session, and return 25 orders unless you raise `limit`.

**Single order returns an object, multiple orders return an array.** Handle both shapes.

**Downstream rejections can arrive as HTTP 200** with an `errors` property that the documented order fields don't list. Log the whole response body rather than mapping fields.

**`preview=true` validates buying power** and returns cost and commission, but it can't predict a later rejection downstream.

Also worth noting: the error table still describes `TooSmallEquityForDayTrading` as a violation below $25,000 in equity. FINRA Regulatory Notice 26-10 replaced the day trading rules, including that threshold, with intraday margin standards effective June 4, 2026, with phase-in through October 20, 2027. Tradier's pages don't say when its own validation changes, so treat the error code as something that may or may not still fire.

## MCP server: the AI tooling angle

Tradier runs a hosted MCP server, no local process required, using Streamable HTTP and authenticated with your personal API token. The FAQ lists ChatGPT, Claude (web, desktop, and code), Cursor, and Gemini CLI as clients, and states any plan works, including free Lite.

The server exposes 22 tools: one documentation search plus 21 brokerage tools covering account data, market data, trading, and watchlists. Order tools handle stocks, single-leg options, multi-leg options of two to four legs, and OCO, OTO, and OTOCO orders. No tool moves money; account history including transfers is readable but a transfer can't be initiated.

Paper trading is a `PAPER_TRADING` configuration switch paired with your sandbox token. Historical option quotes are not among the 22 tools, so backtesting still needs a separate data source.

## Two things to confirm before you deposit

**The promo needs $500 and 30 days.** New customers registering through the pricing page can get two months of Pro or Pro Plus free, but the terms require a $500 minimum deposit within 30 days of registration to qualify. After the two months, billing reverts to $10 or $35 a month. The offer can't be combined with other promotions, isn't transferable, and can't be applied to multiple accounts under one user or household. Read it as a two-month trial with a funding condition, not a permanent discount.

**Futures require a second account at a different entity.** Futures trading sits under Tradier Futures Inc., a separate application with a $500 account minimum, and the two accounts can't currently move money internally. Transfers between them go by wire. Futures also carry a $0.35 per contract clearing/routing fee on top of NFA, exchange, and regulatory charges, and platform connections cost $10 a month for CQG or $25 for Rithmic. If you only need equities and options, you never touch any of this.

**The final selection rules:**

- Testing an idea, running a small bot, or trading a handful of times a month: Lite. The API is identical, and you'd need 29 trades to justify Pro.
- Trading stocks or equity options regularly past that threshold: Pro. It's the only upgrade that pays for itself on the rates most people actually pay.
- Index options in volume, futures, or a strategy that gets assigned often: Pro Plus, and only then.
- Building a product for other people to use: check the Partner requirement first, because the standard API grant is personal use.

If the plan choice is settled and you just need the account open, 👉 [pick a plan and start the application here](https://www.marketdata.app/marketdata/aff/go/frvpsa). Applications take about ten minutes, there's no minimum balance for a brokerage account, and the API token is waiting on the settings page once you're approved.
