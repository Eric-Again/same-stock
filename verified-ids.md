# Same Stock - verified CoinGecko IDs

Verified 2026-12-08 ~08:35 WAT via CoinGecko search API
(`https://api.coingecko.com/api/v3/search?query=<TICKER>`) and live prices via
`/coins/markets?vs_currency=usd&ids=...&price_change_percentage=24h`.

Rule applied: a stock is included only if at least 2 issuer tokens return
live prices that cluster tightly around the same value (within a few
percent). Every stock below passed with 3-4 tokens, all within 0.51% of
each other. Names and symbols were read off the returned records and
match the expected tokenized stock.

## NVDA - NVIDIA (4 tokens, spread $0.56 / 0.42%)

| ID | Name | Symbol | Price | 24h | MCap | Vol 24h |
|----|------|--------|-------|-----|------|---------|
| nvidia-bstocks | NVIDIA (bStocks Tokenized Stock) | NVDAB | $134.09 | -2.25% | $169.7M | $93.9M |
| nvidia-xstock | NVIDIA xStock | NVDAX | $134.25 | -2.25% | $122.4M | $11.1M |
| nvidia-ondo-tokenized-stock | NVIDIA (Ondo Tokenized Stock) | NVDAON | $134.41 | -2.09% | $33.7M | $2.7M |
| nvidia-coinbase-tokenized-stock | NVIDIA (Coinbase Tokenized Stock) | NVDAC | $133.85 | -2.39% | $11.6M | $34.8M |

## AAPL - Apple (4 tokens, spread $1.11 / 0.32%)

| ID | Name | Symbol | Price | 24h | MCap | Vol 24h |
|----|------|--------|-------|-----|------|---------|
| apple-xstock | Apple xStock | AAPLX | $349.33 | +0.52% | $12.8M | $4.7M |
| apple-bstocks-tokenized-stock | Apple (bStocks Tokenized Stock) | AAPLB | $348.26 | +0.62% | $7.3M | $1.8M |
| apple-ondo-tokenized-stock | Apple (Ondo Tokenized Stock) | AAPLON | $348.58 | +0.61% | $7.2M | $1.1M |
| apple-coinbase-tokenized-stock | Apple (Coinbase Tokenized Stock) | AAPLC | $348.22 | +0.74% | $2.1M | $3.7M |

## TSLA - Tesla (4 tokens, spread $1.09 / 0.30%)

| ID | Name | Symbol | Price | 24h | MCap | Vol 24h |
|----|------|--------|-------|-----|------|---------|
| tesla-xstock | Tesla xStock | TSLAX | $369.03 | -9.92% | $59.5M | $14.6M |
| tesla-ondo-tokenized-stock | Tesla (Ondo Tokenized Stock) | TSLAON | $370.06 | -9.59% | $24.4M | $11.2M |
| tesla-bstocks-tokenized-stock | Tesla (bStocks Tokenized Stock) | TSLAB | $369.28 | -9.97% | $16.1M | $14.6M |
| tesla-coinbase-tokenized-stocks | Tesla (Coinbase Tokenized Stocks) | TSLAC | $368.97 | -10.06% | $2.4M | $6.5M |

Note: the Coinbase Tesla ID is `tesla-coinbase-tokenized-stocks` (plural "stocks"),
unlike the other Coinbase IDs which use singular "stock". Verified from search.

## MSFT - Microsoft (4 tokens, spread $0.48 / 0.10%)

| ID | Name | Symbol | Price | 24h | MCap | Vol 24h |
|----|------|--------|-------|-----|------|---------|
| microsoft-xstock | Microsoft xStock | MSFTX | $461.01 | +2.31% | $7.1M | $0.27M |
| microsoft-ondo-tokenized-stock | Microsoft (Ondo Tokenized Stock) | MSFTON | $460.86 | +2.09% | $6.0M | $1.0M |
| microsoft-bstocks-tokenized-stock | Microsoft (bStocks Tokenized Stock) | MSFTB | $460.59 | +2.28% | $2.9M | $0.95M |
| microsoft-coinbase-tokenized-stock | Microsoft (Coinbase Tokenized Stock) | MSFTC | $460.53 | +2.27% | $1.2M | $4.4M |

## GOOGL - Alphabet (4 tokens, spread $0.63 / 0.22%)

| ID | Name | Symbol | Price | 24h | MCap | Vol 24h |
|----|------|--------|-------|-----|------|---------|
| alphabet-bstocks-tokenized-stock | Alphabet (bStocks Tokenized Stock) | GOOGLB | $289.83 | +1.06% | $69.8M | $9.0M |
| alphabet-xstock | Alphabet xStock | GOOGLX | $290.07 | +1.01% | $66.2M | $4.6M |
| alphabet-class-a-ondo-tokenized-stock | Alphabet Class A (Ondo Tokenized Stock) | GOOGLON | $289.44 | +0.95% | $23.3M | $4.4M |
| alphabet-coinbase-tokenized-stock | Alphabet (Coinbase Tokenized Stock) | GOOGLC | $289.61 | +0.98% | $10.8M | $12.5M |

Note: GOOGL tokens use the `alphabet-` prefix, not `googl-`. Verified from search.

## AMZN - Amazon (4 tokens, spread $0.36 / 0.14%)

| ID | Name | Symbol | Price | 24h | MCap | Vol 24h |
|----|------|--------|-------|-----|------|---------|
| amazon-xstock | Amazon xStock | AMZNX | $256.51 | +0.93% | $9.9M | $2.7M |
| amazon-ondo-tokenized-stock | Amazon (Ondo Tokenized Stock) | AMZNON | $256.17 | +0.91% | $9.4M | $1.2M |
| amazon-bstocks-tokenized-stock | Amazon (bStocks Tokenized Stock) | AMZNB | $256.37 | +0.84% | $4.5M | $2.2M |
| amazon-coinbase-tokenized-stock | Amazon (Coinbase Tokenized Stock) | AMZNC | $256.15 | +0.77% | $2.7M | $11.2M |

## META - Meta Platforms (3 tokens, spread $0.10 / 0.015%)

| ID | Name | Symbol | Price | 24h | MCap | Vol 24h |
|----|------|--------|-------|-----|------|---------|
| meta-platforms-ondo-tokenized-stock | Meta Platforms (Ondo Tokenized Stock) | METAON | $657.08 | +5.27% | $9.4M | $1.9M |
| meta-xstock | Meta xStock | METAX | $657.14 | +5.06% | $9.3M | $2.4M |
| meta-coinbase-tokenized-stock | Meta (Coinbase Tokenized Stock) | METAC | $657.18 | +5.11% | $6.0M | $12.4M |

Note: no bStocks Meta token appeared in the top 20 search results. 3 tokens is enough.

## SPY - S&P 500 ETF (3 tokens, spread $3.70 / 0.51%)

| ID | Name | Symbol | Price | 24h | MCap | Vol 24h |
|----|------|--------|-------|-----|------|---------|
| sp500-xstock | SP500 xStock | SPYX | $723.46 | -0.47% | $81.8M | $4.7M |
| spdr-s-p-500-etf-ondo-tokenized-etf | SPDR S&P 500 ETF (Ondo Tokenized ETF) | SPYON | $727.16 | -0.66% | $49.9M | $1.0M |
| spy-bstocks-tokenized-stock | SPY (bStocks Tokenized Stock) | SPYB | $724.29 | -0.49% | $26.3M | $1.8M |

Note: no Coinbase SPY token appeared in the top 20 search results. The Ondo
entry is an ETF, not a stock, but it is the same S&P 500 exposure. 3 tokens is enough.

## AMD - Advanced Micro Devices (4 tokens, spread $0.50 / 0.11%)

| ID | Name | Symbol | Price | 24h | MCap | Vol 24h |
|----|------|--------|-------|-----|------|---------|
| amd-xstock | AMD xStock | AMDX | $444.35 | +0.15% | $6.6M | $0.56M |
| advanced-micro-devices-bstocks-tokenized-stock | Advanced Micro Devices (bStocks Tokenized Stock) | AMDB | $443.85 | -0.14% | $4.4M | $1.8M |
| amd-ondo-tokenized-stock | AMD (Ondo Tokenized Stock) | AMDON | $444.17 | +0.23% | $2.5M | $1.3M |
| advanced-micro-devices-inc-coinbase-tokenized-stock | Advanced Micro Devices, Inc. (Coinbase Tokenized Stock) | AMDC | $444.29 | -0.03% | $0.56M | $4.3M |

Note: AMD bStocks and Coinbase IDs use the full `advanced-micro-devices-`
prefix. Verified from search.

## Summary

9 stocks verified, 34 tokens total. Every stock has 3-4 live issuer tokens
and every token price clusters within 0.51% of its siblings, which is the
sanity check that the IDs point at the same underlying stock.
