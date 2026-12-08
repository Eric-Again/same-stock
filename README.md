# Same Stock

One stock. Three tokens. Three prices.

On Base, the same stock exists as several tokens from different issuers
(xStocks, bStocks, Ondo, Coinbase). Each version is a separate token with
its own price and liquidity, so the same stock trades at slightly different
prices. Same Stock shows every tokenized version of a popular stock side by
side, live, so you can see which token is cheapest and which is most liquid.

## Track

Base Stocks Maxxing Season, Programmable Stock Markets track.
Submissions close Dec 12, 2026, 11:59 PM UTC (Dec 13, 12:59 AM Lagos).

## What it does

- Pick a stock (NVDA, AAPL, TSLA, MSFT, GOOGL, AMZN, META, SPY, AMD).
- See every tokenized version on Base as a card: issuer, symbol, live price,
  24h change, market cap, 24h volume.
- Spread banner: cheapest vs most expensive token, in dollars and percent.
- Two verdict lines: cheapest token right now, and most liquid token.
- A short plain-language explainer of why one stock has multiple prices.

## Data

Live prices from the CoinGecko free API, no key, fetched client-side on load
from `/coins/markets`. All 34 token IDs were verified live on 2026-12-08
(see `verified-ids.md` for the IDs, names, symbols, and the sanity check
that each stock's tokens cluster within 0.51% of each other).

## Eligibility note

This is an information and analytics tool only. It has no wallet, no backend,
no transactions, and no trading. It does not enable trading for any user.

## Files

- `index.html` - the whole app, single static file, no build step.
- `verified-ids.md` - every verified CoinGecko ID with its source.

## Run it

Open `index.html` in a browser. It fetches live prices from CoinGecko on load.
