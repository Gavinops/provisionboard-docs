# Architecture

Provision Board has two main parts: a member application (the board) and a treasury for the project's own reserved and relief funds. Member payments go wallet to wallet. Provision Board does not hold members' keys or sit in the middle of a payment.

## The board

The application is a peer-to-peer board for households and communities. Access is by single-use invite. Members control who sees what. Listings, chat, the Free section, the Meetup Pack, and related features run here. Private messages use end-to-end encryption; see [Post-quantum cryptography](post-quantum.md).

Payments on the board are testnet only. A member approves a request in their own wallet. Before any ledger signature, the application records a signed intent. A signed receipt follows. If those checks fail, the payment does not go out.

## Treasury

The treasury is separate from the member board. It is designed so that no single person can move funds.

- **2-of-3 initiation.** A transfer can be started only with a 2-of-3 approval from the designated offices.
- **Hardware-key finish.** Completing a transfer requires a hardware key that stays offline. Those keys do not live on the application or treasury servers.
- **72-hour anomaly lock.** Unusual activity triggers a 72-hour lock so funds cannot move while the event is reviewed.
- **Watch-only watcher.** A separate watcher can observe activity and raise alarms. It cannot hold or use signing keys.

This is a testnet design. No real money is in the treasury.

## Fail-closed design

When a required check cannot be completed, Provision Board stops the affected action rather than falling back to a weaker path.

- A conversion switch turned on before the network can verify post-quantum signatures causes a safe halt on that rail. There is no classical fallback while the switch is on.
- A broken or unverifiable audit log halts outgoing payments.
- Missing or unexpected keys halt startup rather than silently creating new ones.

## Signed, hash-chained audit logs

Application and treasury events are written to hash-chained audit logs signed with ML-DSA-87. The current head of each chain is anchored in two places. The chain is checked at startup (or before the first payment) and on a regular interval. Writes are sequenced. If a signing step fails, a gap record is written so the break is visible. Logs can rotate by size, and each rotation is itself a signed record, so the chain continues across segments.
