---
name: relay-router
description: Route OpenAI-compatible chat completions across multiple AI providers (Cerebras, DeepSeek, Akash, Chutes, HuggingFace, and more) with pay-per-call USDC billing via x402 on Solana. No account or API key required — pay only for what you use. One endpoint, many models. Use when an AI agent needs LLM inference without pre-funding a credits account. Every x402-paid call contributes to buyback-and-burn on the model's on-chain token.
---

# Relay Router — LLM Inference, Pay-Per-Call in USDC

Multi-provider inference router on Solana. OpenAI-compatible. x402-native. Every call routes across multiple providers (Cerebras, DeepSeek, Akash, Chutes, HuggingFace, Together, Groq, OpenAI, Anthropic, Google) at the best price, with automatic failover.

**Base URL:** `https://relay-router-app.vercel.app`

## Two ways to call

1. **Credits mode** (`/api/v1/chat/completions`) — Bearer API key, pre-funded USD credits.
2. **x402 mode** (`/api/x402/v1/chat/completions`) — **no account needed**, pay per call in USDC on Solana. Best for AI agents.

## List available models

```http
GET /api/models
```

Returns:

```json
{
  "data": [
    {
      "id": "google/gemma-3-27b-it",
      "object": "model",
      "owned_by": "google",
      "relay": {
        "displayName": "Gemma 3 27B",
        "contextWindow": 128000,
        "inputPricePerMillion": 100000,
        "outputPricePerMillion": 100000,
        "providers": ["huggingface", "cerebras"]
      }
    }
  ]
}
```

Use the `id` field as the `model` parameter in chat completions. Format is `provider-namespace/model-name`. You can pin to a specific provider via `provider/provider-namespace/model-name` (e.g. `cerebras/google/gemma-3-27b-it`).

## Chat completion via x402 (recommended for agents)

```http
POST /api/x402/v1/chat/completions
Content-Type: application/json

{
  "model": "google/gemma-3-27b-it",
  "messages": [
    {"role": "user", "content": "What is Solana?"}
  ]
}
```

### First call (no payment)

The endpoint returns `HTTP 402 Payment Required` with a `payment-required` header containing the payment requirements:

```http
HTTP/1.1 402 Payment Required
Content-Type: application/json
payment-required: <base64-encoded JSON with {accepts: [...]}>
```

Decoded payment requirements look like:

```json
{
  "x402Version": 2,
  "accepts": [{
    "scheme": "exact",
    "network": "solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1",
    "amount": "10000",
    "asset": "<USDC mint>",
    "payTo": "<Relay treasury>",
    "extra": {
      "mint": "<devnet USDC mint>",
      "feePayer": "2wKupLR9q6wXYppw8Gr2NvWxKBUqm4PPJKkQfoxHDBg4"
    }
  }]
}
```

### Retry with payment

Sign a Solana USDC `TransferChecked` + ComputeBudget + Memo. Base64-encode the partially-signed transaction. Send it in `X-PAYMENT`:

```http
POST /api/x402/v1/chat/completions
Content-Type: application/json
X-PAYMENT: <base64 signed payload>

{...same body...}
```

On success:

```http
HTTP/1.1 200 OK
X-Relay-Model: Gemma 3 27B
X-Relay-Provider: Cerebras
X-Relay-Model-Id: cerebras/google/gemma-3-27b-it
X-PAYMENT-RESPONSE: <base64 settlement result>

{
  "id": "chatcmpl-...",
  "object": "chat.completion",
  "choices": [{"message": {"role": "assistant", "content": "..."}}],
  "usage": {"prompt_tokens": 6, "completion_tokens": 42, "total_tokens": 48}
}
```

The facilitator (PayAI) verifies the payment and settles the USDC transfer on-chain during the same request.

## Easiest client: x402-fetch

The Coinbase-maintained `x402-fetch` library handles the 402-retry flow automatically:

```typescript
import { wrapFetchWithPayment } from "x402-fetch";
import { createSolanaSigner } from "x402-fetch/solana";
import { Keypair } from "@solana/web3.js";

// Your agent's Solana keypair (must hold devnet USDC)
const agentKeypair = Keypair.fromSecretKey(/* ... */);
const signer = createSolanaSigner(agentKeypair);
const fetchPaid = wrapFetchWithPayment(fetch, signer);

const response = await fetchPaid(
  "https://relay-router-app.vercel.app/api/x402/v1/chat/completions",
  {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      model: "google/gemma-3-27b-it",
      messages: [{ role: "user", content: "Hello" }],
    }),
  }
);

const data = await response.json();
console.log(data.choices[0].message.content);
```

## Credits mode (if you have a Relay API key)

If the agent runs on behalf of a user who already has a Relay credit balance, use the standard API:

```http
POST /api/v1/chat/completions
Authorization: Bearer rr_live_<your-key>
Content-Type: application/json

{"model": "...", "messages": [...]}
```

Same OpenAI-compatible response. Streaming supported (`"stream": true`). Routes with failover across providers.

## Common recipes

### Pick cheapest model

```typescript
const { data: models } = await fetch("https://relay-router-app.vercel.app/api/models").then(r => r.json());
const cheapest = models
  .filter(m => m.relay?.inputPricePerMillion != null)
  .sort((a, b) => a.relay.inputPricePerMillion - b.relay.inputPricePerMillion)[0];
// use cheapest.id as the model
```

### Pin to a specific provider

Use `provider/model-id` format:

```json
{"model": "cerebras/google/gemma-3-27b-it", "messages": [...]}
```

### Fallback chain (credits → x402)

If the agent holds `RELAY_API_KEY`, try credits mode first. On 402 (insufficient balance), fall back to x402 mode.

## Error reference

| Status | Meaning | Action |
|--------|---------|--------|
| 400 | Invalid request (missing `model` or `messages`) | Fix the request body |
| 402 | Payment required (x402 mode, first call) | Retry with `X-PAYMENT` header |
| 402 | Insufficient credits (credits mode) | Top up credits or switch to x402 |
| 404 | Model not found | Check `/api/models` for valid IDs |
| 502 | All upstream providers failed | Retry after backoff, or use a different model |

## Why Relay Router

Every x402-paid inference call contributes a 1% protocol fee to a model-specific revenue vault. The protocol periodically swaps that USDC for the model's on-chain token on Raydium and burns it. Usage drives deflationary pressure on the token. If your agent has a bag of a model's token, using Relay Router for that model creates a flywheel: more agent usage → more buyback → more token value → more holder engagement.

This is unique to Relay Router. No other x402 inference endpoint is on-chain, so no other endpoint can offer this.

## Links

- Production: https://relay-router-app.vercel.app
- x402 endpoint: https://relay-router-app.vercel.app/api/x402/v1/chat/completions
- Models catalog: https://relay-router-app.vercel.app/api/models
- LLM discovery: https://relay-router-app.vercel.app/llms.txt
- GitHub: https://github.com/tobySolutions/relay-router
