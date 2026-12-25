# EliteProTech V2 source delta — 25 December 2026

This is a source-level feature and security review for EPHENYX selection. It does not authorize importing upstream code, dependencies, credentials, provider endpoints or command layouts.

## Revisions inspected

- V1 latest visible main commit: [cb8ea6ffd691](https://github.com/EliteProTech/ELITE-PRO-V1/commit/cb8ea6ffd6912eed159ce1d5225fa64f94a2345f), 26 November 2026. No newer V1 commit appeared in the current repository history response.
- V2 latest main commit: [f85006fed9c5](https://github.com/EliteProTech/ELITE-PRO-V2/commit/f85006fed9c5fcf14e1a31e32be0db7a856a2295), 25 December 2026. GitHub reports this commit as unsigned; that is provenance metadata, not evidence of malicious behavior.
- The V2 range from [bc6f0829](https://github.com/EliteProTech/ELITE-PRO-V2/commit/bc6f0829633b8a45d51fb1c4d1a7e91ce9b40954) to the current head contains 25 commits and touches command handlers, event handlers, persistence, AI, group captcha, media and dependencies.
- The latest V2 commit changes only the Facebook downloader API path in `plugins/download/facebook.js`. This is a provider-route change, not a new command capability.

## Newly reviewed capabilities

| Source | Observed capability | EPHENYX assessment |
|---|---|---|
| `plugins/ai/baileysai.js` | A Baileys documentation assistant using DeepWiki MCP, short conversation history and small text/code attachments. | Useful as a specialist reference assistant, not as the natural-chat foundation. Its external MCP receives the prompt and attached file content. Its in-memory conversation key is chat + sender, without an explicit account/tenant identifier. EPHENYX must disclose external processing, require consent for file submission, and bind history to authenticated tenant + bot + chat + sender. |
| `lib/events/autoviewonce.js` | Optional automatic handling of incoming view-once content, sending a normal copy to a configured destination. | Do not port as an anti-view-once feature. It changes the privacy semantics of another person's disappearing media. Even though the upstream setting defaults off, any EPHENYX feature in this area must remain limited to the user's own message handling and transparent controls; do not create a hidden bypass. |
| `lib/events/viewonce-reaction.js` | A reaction-triggered route for a stored view-once message to the connected account. | Exclude from adoption as a general-purpose recovery shortcut. It still depends on stored original media being available and must not be described as guaranteed retrieval. |
| `lib/groupcaptcha.js` and `plugins/group/captcha.js` | Group join challenge with random arithmetic question, reply-to-prompt verification, timeout and removal of unverified members. | Potentially useful Tier II moderation option. Before adaptation, add global and per-group pending limits, attempt limits, bounded timer restoration, admin/bot-admin checks, race tests for leave/remove during verification, and clear group-level opt-in. |
| `lib/events/antichannel.js` | Detects forwarded channel posts and channel invite links, then applies the group's configured moderation rule. | Candidate only if users select channel-forward moderation. Keep per-group settings, admin exemptions and clear warnings. |
| `plugins/tools/notes.js` | Personal notes with list/read/save/delete operations and a per-sender note count cap. | Good low-risk utility candidate. EPHENYX should add a total storage cap, retention/clear controls and tenant-scoped storage; a per-sender cap alone does not bound total JSON size. |
| `lib/persistence.js` | Local JSON persistence or MongoDB-backed key/value records, with queued MongoDB writes. | Architecture reference only. The single collection/key namespace needs explicit tenant partitioning before any multi-bot SaaS reuse. Failed queued writes are logged but do not propagate to the caller, so durable-write status must be surfaced before treating sensitive state as saved. |
| `plugins/download/facebook.js` | Facebook URL validation, API response checks and a narrow output-host suffix allowlist. | Useful validation pattern, but it is provider-specific. Validate exact host boundaries, redirects at the actual fetch layer, content type and streamed byte limits in EPHENYX's own API. |

## Security and reliability observations

### Specialist AI assistant

The DeepWiki plugin limits prompt and attachment sizes, applies a request timeout, bounds conversation count and history turns, and labels attachment content as untrusted reference material. Those are useful controls.

Remaining concerns:
- Prompt and attachment content is sent to a third-party MCP endpoint. The inspected handler has no per-request user consent or explicit privacy notice.
- Conversation keys omit a tenant/account identifier. If the plugin were reused in a shared multi-account process, identical chat/sender identifiers could collide.
- The request response is read fully as text before parsing; no explicit response-byte ceiling is applied.
- In-memory histories have no user-facing retention policy beyond expiry and the reset command.

EPHENYX AI should keep command dispatch ahead of natural chat, use tenant-signed context, enforce group mention/reply/opt-in rules, and expose only reviewed allowlisted tools. Never pass owner controls, pairing/session operations, filesystem, shell, eval or unrestricted network access to a model.

### Automatic view-once handling

The upstream configuration defaults `AUTO_VIEW_ONCE` to false. When enabled, the handler buffers downloaded media into memory, has no explicit byte ceiling in the inspected download loop, and starts capture work without awaiting it in the event handler. It marks an event processed before the asynchronous capture finishes. This can prevent a later retry after a transient download failure and can create memory pressure with large media or bursts.

This is not a safe implementation template for EPHENYX AntiViewOnce. The correct EPHENYX acceptance test remains actual media delivery on supported WhatsApp clients, with no claim of success based only on forwarding an encrypted message envelope.

### Group captcha

The pending-record ceiling is applied per group, not as a global cap. The inspected answer path increments an attempt counter but does not enforce a maximum attempt count. Any EPHENYX adaptation must bound total pending state and verification attempts and prove timer cleanup across reconnects, leave events and group-setting changes.

### Persistence

The upstream persistence helper can fall back to local JSON or use MongoDB, but the collection key is a filename-like name without a tenant prefix. The queued MongoDB write chain catches and logs failures, while the public write helper returns before durable completion. Do not reuse this as a multi-tenant CLOUD data layer without partition keys, per-tenant authorization, explicit durability results and backup/restore tests.

## Feature shortlist update

| Candidate | Tier | Conditions before selection |
|---|---|---|
| Group join captcha | II | Global/per-group caps, max attempts, admin checks, opt-in, timer/reconnect tests |
| Personal notes | I | Tenant isolation, total storage bound, retention and clear-all controls |
| Channel-forward moderation | II | Per-group opt-in, admin exemptions, event-type tests |
| Specialist Baileys documentation assistant | Research | External-processing notice, attachment consent, tenant-bound history, response cap |
| Automatic view-once capture/reaction relay | Excluded | Privacy-sensitive; not a general EPHENYX recovery feature |
| MongoDB/local JSON persistence pattern | Engineering reference | Tenant partitioning and durable-write contract required |

Existing feature candidates such as polls, hashing, participant administration and group XP remain subject to their previously recorded safeguards.

## EPHENYX non-regression requirements

- Preserve PRO/OFC command UX and layouts, especially `song.js`.
- Do not copy upstream provider URLs or credentials into bot commands; use the EPHENYX API configuration boundary.
- Keep AI default-off until tenant isolation, command priority, privacy and group interaction tests pass.
- Keep CLOUD runtime execution disabled until isolation, egress controls, secret injection, resource limits, logs, health checks, persistent volumes and restore tests are verified.
- Treat unsigned upstream commits as a provenance signal to review, not as proof of compromise.

## Verification boundary

This is a source inspection and architecture assessment only. Upstream services were not availability-tested. No EPHENYX runtime behavior, WhatsApp device behavior, dependency compatibility or production configuration is certified by this document. No upstream code or dependencies were imported.
