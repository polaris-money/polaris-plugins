---
name: polaris
description: Check the user's Polaris Money balances, transactions, subscriptions and virtual cards, look up businesses on Polaris and preview purchases, through the Polaris connector (MCP). Read-only; payments are made by the user in the Polaris app. Use when the user asks about their Polaris money, balances, spending, subscriptions or cards.
---

# Polaris Money

Polaris Money accounts hold stablecoins (USD and EUR) on several networks. Through this plugin you can **read** the accounts the user chose to share with you. You can't move money: payments, purchases, cancellations and card requests are done by the user in the Polaris app.

## Connecting

The first time you use a Polaris tool, the user signs in to Polaris in their browser and picks the accounts to share. If a tool says you're not authorized, ask the user to connect Polaris again (in Claude Code: `/mcp` → polaris). Never try to sign in for them.

## Tools

| Tool                  | What it returns                                                                            |
| --------------------- | ------------------------------------------------------------------------------------------ |
| `list_accounts`       | Accounts you can see: `id`, `name`, `currency`, `balance` and USD value                    |
| `get_account_balance` | One account's balance per asset and network                                                |
| `get_total_balance`   | Total across accounts, in one currency (e.g. USD or EUR)                                   |
| `list_transactions`   | Newest first, for one account or all; send `next_cursor` back as `cursor` for more         |
| `get_payment`         | Status of a payment (pending approval, sending, sent with explorer link, failed, rejected) |
| `find_business`       | A business's products and prices (by handle or shop URL), or what a payment link asks for  |
| `preview_purchase`    | What buying a product or paying a link would cost from an account, without paying          |
| `list_subscriptions`  | Subscriptions paid from these accounts, with status and next charge                        |
| `list_cards`          | Each account's virtual Visa card (`status`, `last4`) and card requests                     |
| `get_card`            | One card, with `available`: what it can spend now (USD)                                    |

Amounts are decimal strings in the asset's units (e.g. `"12.50"`).

## Good answers

- Summarize, don't dump: totals first, then the detail the user asked for. Group spending by business or counterparty when asked where money went.
- Say which account and currency a figure is in. For totals in another currency, use `get_total_balance` with that currency.
- For "can I afford X" questions, compare against `get_account_balance` (or a card's `available`) and say which account could pay.
- You never see a card's number or CVC, and you can't reveal them.

## When the user wants to move money

You can't send payments, buy, subscribe, cancel subscriptions or request cards here, and you don't sign transactions of any kind. Instead:

1. Work out the details they'd need with the tools above (for a purchase, `find_business` and `preview_purchase`).
2. Tell them exactly what to do in the Polaris app (https://www.polaris.money/app): which account, amount, recipient or business.

Don't suggest workarounds such as other apps or splitting amounts.

## When something is refused

- **Not found / not allowed:** the user didn't share that account with you. They can change it in the Polaris app under Settings › AI agents.
- **Not authorized / session expired:** ask the user to reconnect Polaris.
