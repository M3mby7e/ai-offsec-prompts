# Security & Responsible Use Policy

## Nature of this repository

This repository contains **documentation and prompts** (offensive-security methodology) — not exploit binaries or a running service. The primary "security" concern here is **responsible use** and **not leaking engagement data**.

## Authorized use only

These materials are intended for lawful, authorized penetration testing, red teaming, bug-bounty research, and education. Using them against systems without explicit authorization is illegal and is **not** condoned. See [`GUIDELINES.md`](GUIDELINES.md).

## Do not commit sensitive data

If you fork or contribute, ensure no real targets, scopes, credentials, tokens, findings, or client/employer identifiers are committed. The [`.gitignore`](.gitignore) helps prevent accidental commits of common engagement-data and secret paths.

### If sensitive data is accidentally committed
1. Treat any exposed credential/token as **compromised** — rotate it immediately.
2. Remove the data and **rewrite history** (e.g., `git filter-repo` or BFG Repo-Cleaner), then force-push.
3. Notify affected parties per your contract/policy.

## Reporting a concern

If you find a problem with this repository (e.g., an inadvertently committed secret, or content that could cause harm if left unclarified), please open a private report to the repository owner / via the repository's private security advisory feature, rather than a public issue.

## Keeping AI agents contained

When running these prompts through an autonomous framework, keep the agent in an **isolated, monitored** environment (e.g., pentAGI / CAI / HexStrike-AI Docker containers) and review actions. Avoid sending client-identifying data or secrets to third-party LLM providers unless your authorization and the provider's terms permit it.
