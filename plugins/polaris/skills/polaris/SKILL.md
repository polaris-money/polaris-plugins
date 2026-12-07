---
name: polaris
description: Check balances and transactions, send stablecoin payments, buy from businesses, manage subscriptions and see or request virtual cards on the user's Polaris Money accounts, through the Polaris connector (MCP) or the `polaris` CLI. Use when the user asks about their Polaris money, balances or payments, or asks you to pay someone or buy something with Polaris.
---

# Polaris Money

Polaris Money accounts hold stablecoins (USD and EUR) on several networks. You act on them as an AI agent the user connected: you only see the accounts they chose, and payments are refused above the limits they set.

## Connecting

Use the **Polaris tools** (the `polaris` MCP server this plugin adds). The first time, the user signs in to Polaris in their browser and picks the accounts and limits to give you. If the tools say you're not authorized, ask the user to connect Polaris (in Claude Code: `/mcp` → polaris). Never try to sign in for them.

## Reading

| Tool                  | What it returns                                                                                     |
| --------------------- | --------------------------------------------------------------------------------------------------- |
| `list_accounts`       | Accounts you can use: `id`, `name`, `currency`, `balance`, USD value, and `kind` (`agent` accounts) |
| `get_account_balance` | One account's balance per asset and network                                                         |
| `get_total_balance`   | Total across accounts, in one currency                                                              |
| `list_transactions`   | Newest first; pass `next_cursor` back as `cursor` for more                                          |
| `get_payment`         | Status of a payment you made                                                                        |
| `find_business`       | A business's products and prices (by handle or shop URL), or what a payment link asks for           |
| `preview_purchase`    | What a purchase would cost and do, without paying                                                   |
| `list_subscriptions`  | Subscriptions paid from these accounts                                                              |
| `list_cards`          | Each account's card (`status`, `last4`, `account_id`) and card requests                             |
| `get_card`            | One card, with `available`: what it can spend now (USD)                                             |

Amounts are decimal strings in the asset's units (e.g. `"12.50"`).

## Agent accounts

When the user connects you, they can give you **an account of your own** (an agent account, `kind: "agent"`). It's the safest setup, and the one to suggest:

- You can only spend what the user moves into it, so its balance is your budget. If it runs low, ask the user to top it up in the Polaris app.
- Each payment may be capped. The wallet provider refuses anything above the cap, or anything that isn't a plain payment.
- Agent accounts can't start subscriptions.

## Moving money

Payments are real and can't be undone. Before `send_payment`, `purchase` or `cancel_subscription`:

1. Work out the details with the reading tools: the account, and which asset and network hold enough (`get_account_balance`). For purchases, run `preview_purchase` first.
2. Tell the user exactly what will happen: amount, asset, network, recipient or business, which account it comes from, and for subscriptions how often it renews.
3. Only after they clearly confirm, call the tool. Never pay on your own initiative.

A payment's `status` tells you what happened:

- `sent`: done; share the explorer link with the user.
- `sending`: on its way; check again with `get_payment`.
- `pending_approval`: an account owner or teammate has to approve it in the Polaris app.
- `awaiting_signature`: the account owner must open the Polaris app to sign it.
- `rejected` or `failed`: tell the user, with the error if there is one.

## Cards

Each USD account has at most one virtual Visa debit card; it spends the account's money as purchases happen. You can see the card of every account you can access, but never its number or CVC.

To get a card for an account that has none, tell the user, then call `request_card`. Nothing is issued yet: the account owner gets a notification and finishes it in the Polaris app. Check later with `list_cards`; the request turns `completed` with a `card_id`, and the card's `status` goes from `pending_approval` to `active` once the owner approves it.

## When something is refused

- **Over a limit** (per payment or monthly): don't split the payment to get around it. Tell the user; they can raise the limit in the Polaris app under Settings › AI agents.
- **Insufficient funds:** that asset on that network doesn't hold enough. Check other networks with `get_account_balance`, or tell the user.
- **Not found / not allowed:** you weren't given access to that account.
- **Card exists:** that account already has its card (one per account); use it.

## Without the connector: the CLI

If the Polaris tools aren't available (for example in a terminal agent without MCP), use the Polaris CLI instead. It does the same things with the same limits:

1. Run it with `npx @polarismoney/cli` (Node.js 20+), or install it with `npm install -g @polarismoney/cli` and run `polaris`.
2. Check it's connected: `polaris accounts --json`. If it isn't, ask the user to run `polaris login` themselves; it opens their browser.
3. Always pass `--json` and read the JSON. `polaris --help` lists every command (`balance`, `transactions`, `pay`, `shop`, `buy`, `subscriptions`, `unsubscribe`, `cards`, `request-card`, `payment`).
4. Commands that pay need `--yes`, which you only pass after the user confirmed, exactly as above.
