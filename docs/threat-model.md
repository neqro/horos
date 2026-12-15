# Threat model (outline)

Horos assumes the agent can be wrong. The boundary must hold anyway.

## Threats we design against

- **Hallucinated or fat-finger orders** — size/leverage caps and
  depth-aware slippage checks bound the blast radius.
- **Prompt injection** — injected instructions still pass through the
  same policy contract; the agent cannot widen its own rules.
- **Compromised agent session** — no trading key to steal; loosening
  rules is timelocked and owner-signed.
- **Runaway loops** — daily caps, cooldowns, and a daily-loss
  kill-switch stop repeated bad orders.
- **Thin-book manipulation** — slippage is computed from real book
  depth via EL1Read, not from a mid-price oracle.

## Out of scope

- Market risk itself: Horos enforces the owner's rules, it does not
  promise profitable trades or protection from liquidation if the
  owner's own rules allow the risk.
