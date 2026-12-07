# Polaris Money plugins

Plugins that connect AI assistants to [Polaris Money](https://www.polaris.money), a global account for your money powered by stablecoins. They add the Polaris MCP server (OAuth sign-in, you choose which accounts and limits to share) and a skill that teaches the assistant to use it safely.

| Folder            | For                             | What it can do                                                               |
| ----------------- | ------------------------------- | ---------------------------------------------------------------------------- |
| `plugins/polaris` | Claude (Claude Code, claude.ai) | Balances, transactions, stablecoin payments, purchases, subscriptions, cards |
| `openai/polaris`  | ChatGPT and Codex               | Read-only: balances, transactions, subscriptions, cards, business lookups    |

## Claude Code

```
/plugin marketplace add polaris-money/polaris-plugins
/plugin install polaris@polaris
```

Then run `/mcp`, pick **polaris** and sign in to Polaris in your browser.

## Learn more

- Guide: https://www.polaris.money/guides/ai-agents
- CLI and agent skill: https://github.com/polaris-money/polaris-cli
- Privacy: https://www.polaris.money/privacy · Terms: https://www.polaris.money/terms
- Support: hello@polaris.money

This repository is generated from the Polaris monorepo; please open issues rather than pull requests.
