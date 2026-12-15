---
title: "Is BUNKER a honeypot? On-chain rug check for the Base token"
description: "Independent on-chain honeypot / rug check for BUNKER (MOLT BUNKER) on Base (0xce16ef461d88256d2d80dfd31f0d9e7a9fd59213), measured 2026-12-15: engine verdict HOLD, risk 20/100, $0 pool liquidity. Re-run it yourself in one keyless call."
---
# Is BUNKER a honeypot? — on-chain rug check (Base)

**Token:** `0xce16ef461d88256d2d80dfd31f0d9e7a9fd59213`
**Chain:** Base · **Measured:** 2026-12-15 · verdict `HOLD` · risk `20/100`

Our engine returned **HOLD** for BUNKER — at least one measured signal warrants caution before you buy.

no verifiable Uniswap v3 WETH-pool liquidity — cannot confirm the position is exitable or size the trade; not safe to auto-buy.

Deepest Uniswap v3 WETH pool held about **$0** of liquidity when measured.

## See the live verdict and size your exit

The numbers above are a point-in-time read — a token's contract and its liquidity can change,
so check it fresh before you trade. The interactive card shows the current GO / HOLD / BLOCK,
and the paid unlock simulates what you would actually recover selling $100 / $1k / $10k / $50k
of BUNKER into this pool after slippage:

**[Open the live BUNKER safety card ->](https://x402-data-api.sigrunner.workers.dev/check?token=0xce16ef461d88256d2d80dfd31f0d9e7a9fd59213)**

## Re-run this check yourself

No account, no key:

```bash
curl "https://x402-data-api.sigrunner.workers.dev/chain/token-report/preview?token=0xce16ef461d88256d2d80dfd31f0d9e7a9fd59213"
curl "https://x402-data-api.sigrunner.workers.dev/gate/swap/preview?token=0xce16ef461d88256d2d80dfd31f0d9e7a9fd59213"
```

The free response gives the verdict, risk score and measured security flags. The `$0.01 USDC`
[x402](https://x402.org) unlock on Base adds the exit-slippage simulation for real trade sizes —
no account needed.

## What this checks, stated plainly

The scan reads the contract and its Uniswap liquidity on-chain: it simulates a `transfer()` to
measure the transfer fee and whether a sell would revert (honeypot), and it reads the mint, pause,
blacklist, ownership-renounced and upgradeable-proxy capabilities. DEX buy/sell swap tax is **not**
measured — only the transfer fee. Base only. This is a heuristic signal to help you avoid obvious
traps, **not financial advice**.

## More Base token checks

- [All token rug checks](token-rug-checks.html)
- [Honeypot check API for Base tokens](honeypot-check-api-base.html)
- [Pre-trade safety gate for AI agents](pre-trade-safety-gate-ai-agents.html)

Independent on-chain scan by [Grey Ridge Signals](https://github.com/rezearcher/greyridge-x402-tools).
Measured on 2026-12-15; re-run the commands above for a current result. Questions: contact@greyridgesignals.ai
