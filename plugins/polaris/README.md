# Polaris Money for Claude

[Polaris Money](https://www.polaris.money) is a global account for your money, powered by stablecoins. This plugin lets Claude use your Polaris accounts as an AI agent you connect yourself:

- Check balances and recent transactions across your accounts.
- Pay people and businesses in stablecoins (USDC, EURC and more) on Tempo, Base, Ethereum and Solana.
- Find a business's products, preview a purchase, buy or subscribe, and cancel subscriptions.
- See each account's virtual Visa card and how much it can spend, or ask for one.

## How it works

The plugin adds the Polaris MCP server (`https://www.polaris.money/api/mcp`) and a skill that teaches Claude how to use it safely. The first time Claude uses it, you sign in to Polaris in your browser and choose which accounts Claude can use and how much it can spend per payment and per month. You can also give Claude an account of its own, so its balance is its budget.

Claude always asks you before it pays. Payments above your approval rules wait for you (or a teammate) to approve them in the Polaris app, and you can disconnect Claude at any time under Settings › AI agents.

If MCP isn't available, the skill falls back to the [Polaris CLI](https://github.com/polaris-money/polaris-cli) (`npx @polarismoney/cli`).

## Install

In Claude Code:

```
/plugin marketplace add polaris-money/polaris-plugins
/plugin install polaris@polaris
```

Then run `/mcp`, pick **polaris** and sign in.

## Links

- Guide: https://www.polaris.money/guides/ai-agents
- Privacy policy: https://www.polaris.money/privacy
- Terms: https://www.polaris.money/terms
- Support: hello@polaris.money
