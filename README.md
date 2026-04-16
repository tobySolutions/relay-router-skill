# Relay Router Skill

An installable skill for AI agents that need LLM inference. One endpoint routes across Cerebras, DeepSeek, Akash, Chutes, HuggingFace, Together, Groq, OpenAI, Anthropic, Google — at the best price, with automatic failover. Pay-per-call in USDC via [x402](https://x402.org) on Solana. No account required.

Live at https://relay-router-app.vercel.app

## Install

### Via skills CLI (Vercel Labs)

```bash
npx skills add tobySolutions/relay-router-skill
```

This symlinks the skill into every supported agent runtime on your machine (Claude Code, Cursor, Codex, Windsurf, Goose, Crush, etc.).

Use `-g` for a global install instead of per-project:

```bash
npx skills add tobySolutions/relay-router-skill -g
```

### Via Claude Code plugin marketplace

```
/plugin marketplace add tobySolutions/relay-router-skill
/plugin install relay-router@relay-router-skill
```

## What it does

Once installed, any agent in that runtime can route LLM calls through Relay Router without needing an API key. It reads the skill manifest (`SKILL.md`) and generates its own `fetch` calls to:

- `POST /api/x402/v1/chat/completions` — pay-per-call inference via x402
- `POST /api/v1/chat/completions` — credits-mode inference (if the agent holds a Relay API key)
- `GET /api/models` — list available models and pricing

## Why x402

The agent pays a few cents of USDC per inference call directly from its own Solana wallet. No pre-funded account. No vendor relationship. The payment settles on-chain during the same request via the [PayAI facilitator](https://facilitator.payai.network).

## Why Relay Router vs. direct provider

Every x402-paid call contributes a 1% protocol fee to a model-specific revenue vault. The protocol periodically swaps that USDC for the model's on-chain token on Raydium and burns it. Usage → buyback → deflationary pressure on the token.

If your agent holds tokens of the models it uses, this creates a flywheel: more usage → more buyback → more token value. No other x402 inference endpoint can do this because no other endpoint is on-chain.

## Manual install

If you're not using the `skills` CLI, clone the repo and copy `.agents/skills/relay-router/SKILL.md` into your agent's skills directory manually. Common locations:

- Claude Code: `.claude/skills/relay-router/SKILL.md` or `~/.claude/skills/relay-router/SKILL.md`
- Cursor: `.cursor/skills/relay-router/SKILL.md`
- Codex: `.codex/skills/relay-router/SKILL.md`

## License

MIT
