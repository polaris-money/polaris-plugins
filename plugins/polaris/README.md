# Polaris Money for Claude

[Polaris Money](https://www.polaris.money) is a global account for your money, powered by stablecoins. This plugin lets Claude read the Polaris accounts you choose to share:

- Balances per account, asset and network, or in total in any currency.
- Recent transactions and where your money went.
- Subscriptions and when they next charge.
- Your virtual Visa cards and how much each can spend (never the card number).
- What a business on Polaris sells, and what a purchase or payment link would cost.

It's read-only: it never sends payments, buys, subscribes, cancels or signs transactions. Moving money stays in the Polaris app.

## How it works

The plugin adds the read-only Polaris MCP server (`https://www.polaris.money/api/mcp/readonly`) and a skill that teaches Claude how to use it. The first time Claude uses it, you sign in to Polaris in your browser and choose which accounts to share. You can disconnect Claude at any time in the Polaris app under Settings › AI agents.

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
