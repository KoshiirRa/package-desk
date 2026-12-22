# Package Desk

Self-hosted package tracking for a household and the AI agents that work for it.

Household members add packages themselves, any number of AI agents add them on someone's behalf, or Package Desk finds them in shipping emails. It checks the carriers on a schedule and tells people and agents when something changes: out for delivery, delivered, delayed.

> **Status: design stage.** There is no code yet. The agreed design is in [`docs/DESIGN.md`](docs/DESIGN.md).

## Planned features

- **Household accounts**: passkeys first, password + TOTP fallback. Everyone sees the shared list, each package has an owner, and gifts can be marked private.
- **Agents, one or many**:
  - **MCP** endpoint with a built-in **OAuth 2.1** server, so connector-capable assistants can add and watch packages as the person who connected them.
  - **REST API** with service tokens for scripts and automations.
- **Tracking**: direct **USPS, UPS and FedEx** adapters, plus a pluggable aggregator for everything else.
- **Intake**: web UI, REST, MCP, a **Linear** adapter, and (later) **email**, through IMAP or a forwarding address, with rules-first parsing and an optional LLM fallback.
- **Notifications**:
  - **Apprise** targets for each person (Discord, ntfy, email, Telegram…)
  - signed **webhooks**
  - a pull-based **change feed** for agents
- **One Docker image**: SQLite and a single volume.

## Roadmap

| Release | Scope |
| :--- | :--- |
| 0.1 | Accounts, packages, web UI, REST, carrier + aggregator tracking, Apprise, Linear adapter |
| 0.2 | OAuth 2.1 + MCP, outbound webhooks, public deployment guide |
| 0.3 | Email intake (IMAP, forwarding address / webhook, rules + optional LLM) |

## License

[AGPL-3.0](LICENSE)
