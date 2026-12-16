# Architecture overview

High-level design. Implementation details land during the build window.

## Flow

1. **Intent** — the agent submits an order intent (market, side, size,
   leverage) to the Horos policy contract on Elysium. The agent holds no
   trading key.
2. **Read** — the contract reads HyperCore state through EL1Read:
   current position, margin, funding, and full order-book depth.
3. **Check** — the intent is evaluated against the owner's policy:
   market allowlist, per-order and daily caps, max leverage/position,
   daily-loss kill-switch, depth-aware slippage (resize or reject),
   funding cap, reduce-only near liquidation, human-approval threshold,
   cooldown/rate limits.
4. **Execute** — passing orders execute through EL1Write on the owner's
   own HyperCore account.
5. **Receipt** — fill, resize, or rejection is recorded onchain with the
   reason, so every agent decision is auditable after the fact.

## Rule changes

- Tightening a rule takes effect immediately.
- Loosening a rule is timelocked, so a compromised agent session cannot
  widen its own boundary.

## Paid risk API (x402)

Read/compute only; execution never depends on a payment succeeding.

- `POST /v1/risk-check` — intent + account → depth-aware slippage,
  liquidation distance, policy verdict (pass / resize / reject) with reason.
- `GET /v1/policy/:id/receipts` — decision/receipt history.

## Multi-chain direction

Horos is built first on Elysium, where EL1Read/EL1Write make the full
design possible: policy checks against live HyperCore state and execution
with onchain receipts.

The policy core itself is chain-agnostic. Chain-specific parts live in
adapters:

- **Elysium adapter** — EL1Read state checks, EL1Write execution, receipts.
- **EVM adapter (roadmap)** — the same policy rules enforced for agent
  wallets on Base/Ethereum and other EVM chains.
- **x402 risk API** — chain-independent by design; any agent can buy a
  pre-trade risk check per call.

Elysium is the first and deepest integration, not a lock-in.
