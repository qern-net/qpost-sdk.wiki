# QPost for Agents

**Status:** designed and decided on 2026-09-23. Not yet built. The design lives in the `qern-net/qpost` repo
under `docs/`, merged to `main` in [qern-net/qpost#57](https://github.com/qern-net/qpost/pull/57) on 2026-10-08.

## What it is

An AI agent gets a real email address in one call, waits for the message it needs, reads the verification
code or action link as structured data, and replies or sends from that address. Two front doors share one
backend:

- a JSON API at `/qp/v3/mailboxes/**`, using the same tenant API key as everything else (optionally scoped
  down to mailboxes only);
- an MCP server at `/mcp` (Streamable HTTP, stateless, Spring AI 2.0), using that key as a Bearer token.

Mailboxes are **ephemeral** (they expire on a timer, no cleanup code) or **persistent** (an agent's standing
identity, with webhooks). It is the third product surface next to Forms and Mail Trace, and changes nothing
on the Mailgun- and SendGrid-compatible surfaces.

## Tiers

| | Free tier | Paid tier |
| --- | --- | --- |
| Address | `<local>@<platform mailbox domain>` (a dedicated domain QPost registers; exact name pending) | `<local>@qp.<your-domain>`, verified and delegated to QPost |
| Features | ephemeral and persistent mailboxes, wait, extraction, attachments, webhooks, MCP, reply-only sending | the same, plus sending to anyone from your domain |
| Limits | monthly allowances per meter; past them the metered action returns 402, reads keep working | none; metered billing |
| Access | sign in, get a key | subscription |

The single asymmetry: mail *from* the platform domain is reply-only, because that domain's reputation is
shared by every free user. No anonymous mailboxes exist; a mailbox always belongs to a signed-in tenant.
This follows the two-tier product principle in `docs/tiers.md`: casual users are always free, regular and
volume users pay, same features in both.

## Decisions (2026-09-23)

| # | Decision |
| --- | --- |
| D1 | No anonymous mailboxes. Free tier = platform mailbox domain behind a sign-in; own-domain mailboxes require a verified, delegated domain. |
| D2 | A dedicated platform mailbox domain (candidates `agentmail.<tld>`, `agents.qpost.email`); registration is an operator step. |
| D3 | Spring AI 2.0 MCP server starter, stateless Streamable HTTP. |
| D4 | TTL 1 h default, 30 d maximum; persistent retention 30 d. |
| D5 | Metered billing with no caps on the paid tier; free-tier allowances per meter. |
| D6 | Scoped API keys, with the security design in `docs/agents/design.md`. |

## Plan

Phases from `docs/agents/tasks.md`. The feature stays behind `sesgun.agents.enabled=false` until phase 3.

0. Prerequisites (operator): register the platform mailbox domain, raw-mail S3 bucket, SES receipt rule.
1. Foundations: schema, properties, metering, MIME parsing, verification extraction (no AWS; unit-testable).
2. Inbound pipeline.
3. Native REST API, receive-only: the first customer-visible slice.
4. Send, reply, webhooks.
5. Lifecycle and tenant receiving domains.
6. Scoped API keys.
7. MCP server and agent discovery (skill, `llms.txt`).
8. Portal, site, docs, release.

Deliberately not in v1: server-side link following, AI-assisted extraction, attachment OCR, WebSocket
delivery (SSE ships), groups/pods, an approval mode for outbound mail, full-text search, IMAP/SMTP access,
drafts, per-message webhooks, catch-all namespaces, multiple platform domains, SMS, and the payment-provider
connector (metering ships; charging does not).

## Where the detail lives

- [`docs/agents.md`](https://github.com/qern-net/qpost/blob/main/docs/agents.md) — overview: who it is for, API
  and MCP surface, inbound pipeline, configuration, metering, scoped keys, abuse controls, prior art.
- [`docs/agents/requirements.md`](https://github.com/qern-net/qpost/blob/main/docs/agents/requirements.md),
  [`design.md`](https://github.com/qern-net/qpost/blob/main/docs/agents/design.md),
  [`tasks.md`](https://github.com/qern-net/qpost/blob/main/docs/agents/tasks.md) — the spec and the phased plan.
- [`docs/tiers.md`](https://github.com/qern-net/qpost/blob/main/docs/tiers.md) — the two-tier product principle.
- [`docs/domain-verification.md`](https://github.com/qern-net/qpost/blob/main/docs/domain-verification.md) —
  one-click domain delegation (Domain Connect, provider detection, delegation checker), designed alongside.

Related: the portal accounts and tiers spec (ad-hoc personal workspaces vs standard tenants, drafted
2026-09-14), which the free tier's self-serve sign-up will ride on — `docs/portal-accounts/`, in review as
[qern-net/qpost#59](https://github.com/qern-net/qpost/pull/59).
