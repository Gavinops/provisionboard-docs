# Provision Board

Provision Board is an ownerless, open-source peer-to-peer marketplace on the XRP Ledger. Members can sell, trade, lend, or give things away. Payments are designed to go straight from one person's wallet to another's.

The project is **testnet only**. Mainnet and lending stay off. There are no real-money payments.

**Website:** [gavinops.github.io/provisionboard-site](https://gavinops.github.io/provisionboard-site/)

## Highlights

- **Marketplace.** List items, arrange meetups at public places (never home addresses), and deal peer-to-peer.
- **Free section.** Give things away with no price, fee, or payment checkout.
- **Offline Meetup Pack.** Take listing and meetup details with you when you may not have a connection.
- **Small capped jars.** The design includes limited, capped amounts for peer-to-peer use, so a jar cannot grow without bound.
- **Hive Mode.** Keep the board and messages working for invited members over local Wi-Fi during an outage. Digital payments stay off until a connection is back.

## Built with Grok Bot

Provision Board is developed primarily with Grok Bot:

- A secretary bot keeps a living record of requirements, claims, and versioned proposal drafts, and checks for contradictions and stale claims.
- An independent security bot red-teams design changes, custody, key ceremonies, and operational plans. It is watch-only and never holds keys.
- A theory partner helps with treasury design, staged releases, and regulatory framing.

See [Security process](docs/security-process.md) for how reviews work.

## Documentation

- [Architecture](docs/architecture.md) — application and treasury design, custody, fail-closed behavior, and audit logs
- [Post-quantum cryptography](docs/post-quantum.md) — CNSA 2.0 algorithms, hybrids, sealed data, signed intents, and conversion switches
- [Security process](docs/security-process.md) — independent review and fix rounds

## Status

Everything described here is a testnet design. No real money is in use. An independent outside audit is planned before any live payments.

---

© 2026 Provision Board. All rights reserved.
