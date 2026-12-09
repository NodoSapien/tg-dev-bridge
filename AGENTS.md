# AGENTS.md — tg-dev-bridge

## Context

ChatOps bridge that notifies Telegram when a development agent or developer finishes a task. High-priority project.

## Tier and review

- `tier_floor`: L4 (P1)
- `priority`: high
- `escalation`: auth, tokens, Telegram or external API changes → L5/P2
- `review`: exception-or-veto; sensitive changes require an evidence packet
- `lane`: free-first; checker must belong to a different model family

## Gates

- `pnpm typecheck`
- `pnpm build`
- `pnpm test:security`

## Sensitive surface

- Never commit or log `TELEGRAM_BOT_TOKEN`, chat IDs or API credentials.
- Use `.env` (ignored); `.env.example` contains placeholders only.
- Run a secret scan before any PR touching config, auth, Telegram or external APIs.

## Autonomy

- Branch and commit with gates; merge and deploy require human approval.
- No external effects without explicit approval.

## Rules

- Do not weaken `SecretRedactor` or `verify-security`.
- If a gate fails twice, stop and park the task with the failure output.
- If the risk cannot be evaluated, stop; do not approve blindly.