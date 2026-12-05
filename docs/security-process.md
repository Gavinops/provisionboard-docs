# Security process

Security review for Provision Board is independent of the team that writes the code.

## Independent reviewer

An independent security bot red-teams design changes, custody, key ceremonies, and operational plans. It is watch-only: it never holds keys and cannot move funds. Findings are fixed, then reviewed again.

## How a round works

1. A change or surface is reviewed.
2. Findings are recorded and ranked.
3. Fixes are applied.
4. The same reviewer checks the fixes.

This test-fix-test loop is repeated. A comprehensive end-to-end test pass is reserved for a planned final review, and an independent outside audit is planned before any live payments. The project stays on testnet until then.

## Recent review

In December 2026, a dedicated review of the encryption and post-quantum controls produced 18 findings. All 18 were fixed across the application and treasury. The fixes covered stronger key handling, signed and anchored audit logs, tighter binding of signed intents and receipts, and sealed data at rest.
