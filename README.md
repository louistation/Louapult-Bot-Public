# Louapult Bot

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Role](https://img.shields.io/badge/Role-Market%20Intelligence%20%26%20Chat-F59E0B?style=flat-square)
![Interface](https://img.shields.io/badge/Telegram-Group%20Bot%20%26%20AI-26A5E4?style=flat-square&logo=telegram&logoColor=white)
![Data](https://img.shields.io/badge/Feed-Live%20Liquidations%20%26%20Derivatives-EF4444?style=flat-square)

A crypto market intelligence, scheduled reporting, and multi-user AI chat bot built for Telegram communities.

Powered by [louistation.xyz](https://louistation.xyz)

> **Architecture Showcase Only:** The source code is private; the `.py` files in this repository expose the project structure without code.

---

## Core Capabilities

- **Unified Market Aggregator:** Consolidates spot prices, derivatives metrics, market dominance, Fear & Greed index, and curated news feeds into a single context engine.
- **Rule-Based Signal Layer:** Computes deterministic market signals shared consistently across both scheduled broadcasts and interactive AI replies.
- **Real-Time Liquidation Analysis:** Processes a live exchange-wide liquidation feed to map price zones where positions have *actually* been wiped out (factual post-liquidation clusters, not speculative heatmaps).
- **Scheduled Group Briefings:** Automatically publishes structured market snapshots to Telegram groups on configurable schedules.
- **Context-Isolated Group AI Chat:** Maintains independent conversation histories per user inside shared group chats.
- **Admin Control Plane:** Built-in role gating for health checks, on-demand report triggers, and service restarts.

---

## System Architecture

| Module | Layer | Responsibility |
| :--- | :--- | :--- |
| `louapult.py` | Entry & Ops | Bot lifecycle, command routing, and administrator controls |
| `lou_core.py` | Foundation | Configuration management, structured logging, and shared utilities |
| `lou_market.py` | Market Engine | Multi-source data ingestion and rule-based signal computation |
| `lou_liq.py` | Liquidation Stream | Live exchange-wide liquidation tracking and price-zone clustering |
| `lou_report.py` | Broadcasting | Scheduled market briefings and formatted group delivery |
| `lou_chat.py` | Conversational AI | Multi-user context management and market-aware chat responses |

---

## Deployment & Security

- **Service-Grade Runtime:** Deployed as a background daemon on a dedicated server.
- **Secret Management:** API keys, tokens, and chat IDs are stored strictly in server-side configuration files, never in source code.
- **Role-Based Access Control:** Interaction is restricted to whitelisted chats/users, with operational commands locked behind administrator permissions.

---

## Disclaimer

Market briefings and AI responses are provided for informational purposes only. Underlying market and liquidation feeds originate from third-party providers and may experience latency or gaps. Nothing here constitutes financial advice.
