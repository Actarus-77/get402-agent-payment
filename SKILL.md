---
name: get402-agent-payment
description: "Enable any AI agent (OpenClaw, Hermes, Claude Code, Codex) to pay for API access using get402's x402 protocol. Pay-per-request in USDC on Base. Verified flow: register → wallet config → API key → 402 → pay → result."
tags:
  - get402
  - payment
  - x402
  - usdc
  - base
  - openclaw
  - hermes
  - agent
---

# get402 Agent Payment

Enables any AI agent to make and receive payments using the get402 x402 protocol.

## Repositories
- **Main repo (private):** `github.com/Actarus-77/get402` — API, SDK, dashboard, landing
- **Agent plugin (public):** `github.com/Actarus-77/get402-agent-payment` — this skill's companion repo

## Verified Flow (testé bout en bout)

```
1. Provider s'inscrit sur dashboard.get402.net
2. Configure son wallet Base dans Settings
3. Crée une API Key (prefix g402_)
4. Protège son endpoint avec le SDK
5. Agent appelle l'API → HTTP 402 avec le wallet du provider
6. Agent paie en USDC → retry avec X-Payment-Tx
7. 99% au provider, 1% tracké pour get402
```

## Provider Wallet

Chaque provider configure son propre wallet dans **Settings**. Sans API key, le payload 402 utilise l'adresse par défaut (`PAYMENT_WALLET_ADDRESS`). Avec l'API key, il utilise le wallet du provider associé à cette clé.

```bash
# Test avec API key → utilise le wallet du provider
curl -X POST https://api.get402.net/demo/analyze \
  -H "Content-Type: application/json" \
  -H "X-Api-Key: g402_..." \
  -d '{"text":"Hello"}'
# → 402 avec le wallet du provider

# Test sans API key → utilise l'adresse par défaut
curl -X POST https://api.get402.net/demo/analyze \
  -H "Content-Type: application/json" \
  -d '{"text":"Hello"}'
# → 402 avec PAYMENT_WALLET_ADDRESS
```

## How Agents Pay

```javascript
// Any agent can pay for API access
const response = await fetch("https://api.example.com/data", {
  headers: { "X-Api-Key": "g402_..." }
});

// If HTTP 402, the agent pays via USDC on Base
// Just include the tx hash and retry
```

## Agent Integration

### OpenClaw Agents
Add to your agent's toolset to enable payment:
```json
{
  "tools": {
    "get402-pay": { "timeoutSec": 30 }
  }
}
```

### Hermes Agents
Load the skill and use:
```
/skill get402-agent-payment
```

Then any endpoint protected with `x402()` middleware will auto-prompt payment.

## Key Concepts

- **1% fee** to get402, **99%** to the API provider
- Settled in USDC on Base network
- No subscriptions, no commitments — pay exactly what you use
- Works with any HTTP API, any framework

## Quick Test

```bash
curl -X POST https://api.get402.net/demo/analyze \
  -H "Content-Type: application/json" \
  -d '{"text":"Hello x402!"}'
# → HTTP 402 with payment details

curl -X POST https://api.get402.net/demo/analyze \
  -H "Content-Type: application/json" \
  -H "X-Payment-Tx: 0x$(openssl rand -hex 32)" \
  -d '{"text":"Paid request!"}'
# → 200 with analysis result (sentiment, confidence, word_count, summary)
```
