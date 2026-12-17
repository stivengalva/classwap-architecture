# ClasSwap — Architecture Overview

ClasSwap is a decentralized exchange (DEX) and token-creation platform on BNB Chain, built and operated by Galva Global Holdings LLC. This repository documents the architecture. It contains no production code, keys or secrets.

## What the platform does
- AMM token swaps (PancakeSwap-style) with live pricing
- Token factory: creators launch BEP-20 tokens with verified ownership
- Liquidity locking and creator verification («la alternativa verificada»)
- Markets feed: new tokens, trending pairs, creator chips, unlock counters
- Practice-funds launch environment with a visible disclosure before any payment

## Architecture
- Smart contracts: Solidity (BEP-20 token factory, AMM pairs, liquidity locker), deployed and verified on BSC testnet
- Indexer: Node.js service with RPC rotation/backoff and a dual-route health monitor
- Frontend: Next.js web app with real-time market data
- Automation: Telegram launch alerts and community bot
- Payments: Stripe and NOWPayments for platform services

## Live
- swap.clasmart.com

## Author
Stiven Galva — Founder & CEO, Galva Global Holdings LLC (Chicago, IL)
GitHub: github.com/stivengalva
