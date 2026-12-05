# Post-quantum cryptography

Provision Board uses CNSA 2.0 algorithms for everything the project can encrypt or sign. The approach is hybrid: a post-quantum algorithm is used together with a classical one, so both would have to be broken.

This work is on the testnet build. The XRP Ledger and member wallets still use classical signatures on-chain today. Provision Board already adds a post-quantum layer around transfers, and has per-network switches ready for when those networks can verify post-quantum signatures.

## Algorithms

- **ML-KEM-1024** (NIST FIPS 203) for key encapsulation, including chat key exchange and sealed data.
- **ML-DSA-87** (NIST FIPS 204) for signatures, including identities, signed intents, receipts, and audit logs.
- **SLH-DSA** (NIST FIPS 205) for root and long-lived signing keys.
- **X25519** in hybrid with ML-KEM-1024 for key exchange.
- Classical signatures (such as Ed25519) in hybrid with ML-DSA-87.
- **HKDF-SHA384** to derive sealing keys, then **AES-256-GCM** for authenticated encryption.

## Sealing

Sensitive values are sealed in an envelope that combines ML-KEM-1024 and X25519, then HKDF-SHA384, then AES-256-GCM. This is used for payment data in the transfer log and for selected application data at rest.

## Communications

Private messages use a hybrid suite: X25519 plus ML-KEM-1024 for key exchange, and Ed25519 plus ML-DSA-87 for signatures, with AES-256-GCM for the message itself. A fresh post-quantum secret is mixed in as the conversation continues. A device that has post-quantum keys will not quietly fall back to a classical-only lock.

Outbound connections prefer a hybrid TLS group with ML-KEM-1024.

## Signed intents and receipts

Before a ledger signature is made, the transfer is bound in a signed intent record: amount, destination, network, sequence, and invoice where applicable, signed with ML-DSA-87. A signed receipt follows. Payment data in the transfer log is sealed as described above.

A signed intent record is an audit and consistency control. A second, offline approver can be required; until that is enabled, the record should not be described as an independent approval.

## Conversion switches

When a network offers post-quantum signing, the project is built so the matching rail can be turned on rather than rebuilt. One flag per network, all default off:

- `PB_PQ_SIGN_XRPL` — XRP Ledger (application and treasury)
- `PB_PQ_SIGN_XAHAU` — Xahau
- `PB_PQ_SIGN_EVM` — EVM settlement (for example Base)
- `PB_PQ_SIGN_XAMAN` — Xaman

A switch may be turned on only after a reviewed capability pin, a live network probe, and a working post-quantum signer are in place. Otherwise that rail enters a safe halt and raises an alarm. There is no classical fallback while the switch is on.

One narrow exception is kept for a protective account lock that never moves funds: that lock may still be signed classically so an emergency lock cannot be blocked, and the event is alarmed.

## What the ledgers still require

On-ledger signatures on today's networks remain classical. That is a network limit, not a missing switch. Third-party services that only accept their own authentication are also outside what this project can upgrade.
