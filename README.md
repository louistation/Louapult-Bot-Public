# Louapult Bot

A crypto market report and chat bot for Telegram groups.

Powered by [louistation.xyz](https://louistation.xyz)

> **This repository only shows the project structure.** The source code is private; the `.py` files here contain no code.

## Features

- **Scheduled market reports** posted to a Telegram group.
- **Market data in one place:** price, derivatives, dominance, Fear & Greed and news feeds.
- **Rule-based signals** computed from that data, shared by the reports and the chat.
- **Liquidation analysis** from a live exchange-wide feed: where positions have already been liquidated. It is not a predictive heatmap.
- **AI chat** with a separate conversation history for each user.
- **Access control and admin commands** for status, on-demand reports and restarts.

## Structure

```
Louapult-Bot/
├── louapult.py       # entry point and admin commands
├── lou_core.py       # configuration, logging and shared helpers
├── lou_market.py     # market data and rule-based signals
├── lou_liq.py        # liquidation feed and price-zone analysis
├── lou_report.py     # scheduled group reports
└── lou_chat.py       # chat with users
```

## Deployment and security

- Runs as a service on a dedicated server.
- Keys and chat settings are stored in a configuration file on the server, never in the source code.
- Only allowed users and chats can talk to the bot; admin commands are restricted to administrators.

## Risk warning

Reports are for information only. Data comes from third parties and can be delayed, incomplete or wrong. Nothing here is financial advice.
