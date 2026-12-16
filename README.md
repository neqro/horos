# Horos

**Your agent can trade. It cannot break your rules.**

Horos is an onchain policy firewall for AI trading agents on Hyperliquid,
enforced through Elysium precompiles.

An agent never holds the trading key. It submits an order intent to a policy
contract on Elysium. The contract reads real HyperCore state through
EL1Read — position, margin, full book depth — and checks the owner's rules:
allowed markets, size and leverage caps, daily-loss kill-switch,
depth-aware slippage, reduce-only near liquidation.

- **Pass:** the order executes via EL1Write; the fill returns onchain as a receipt.
- **Fail:** the order is resized or rejected, with the reason recorded.
- Tightening rules is instant. Loosening them is timelocked.

Horos also exposes a paid risk API over x402: any agent or protocol can buy
a depth-aware pre-trade check per call, settled in USDC, no account needed.

## Status

Building in public for the Elysium Precompiles Hackathon
(registration closes / build starts 21 Jan 2027, submissions 4 Feb 2027).

- Landing + policy simulator: https://horos-vert.vercel.app
- X: https://x.com/horosprotocol
- Giveth: https://giveth.io/project/horos-policy-firewall-for-ai-trading-agents

First user is our own agent, with real (small) money and rules it will
actually hit. Receipts or it didn't happen.

## Docs

- [Architecture overview](docs/architecture.md)
- [Threat model](docs/threat-model.md)
- [Roadmap](docs/roadmap.md)
