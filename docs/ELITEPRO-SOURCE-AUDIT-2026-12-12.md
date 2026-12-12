# EliteProTech V1/V2 source audit — 12 December 2026

This is a source review for feature selection. It does not authorize copying upstream code, dependencies, credentials, branding or command layouts into EPHENYX.

## Revisions inspected

- V1 latest inspected commit: [cb8ea6ffd691](https://github.com/EliteProTech/ELITE-PRO-V1/commit/cb8ea6ffd6912eed159ce1d5225fa64f94a2345f).
- V2 latest inspected commit: [91486df17cf8](https://github.com/EliteProTech/ELITE-PRO-V2/commit/91486df17cf8e76fc7ce16b9b5abb9a05fb51faf).
- V2 dependency manifest: Baileys 7.2.0, Node >=20, Sharp 0.35.6, FFmpeg static 5.3.0, MongoDB driver 6.2.0.

## New source findings

### V2 URL uploader

The latest V2 source routes `uploadToEliteProTechUrl()` through `https://url.eliteprotech.site/api/upload`. The inspected implementation:

- Checks that a path exists, but does not verify with `stat.isFile()`.
- Does not impose a file-size ceiling before streaming.
- Does not set an explicit request timeout or bounded response size.
- Returns `res.data.public_url` without validating its scheme, hostname or shape.
- Does not explicitly constrain redirect behavior.

These are source observations, not proof of an exploitable upstream service. EPHENYX should not import this helper unchanged. Any equivalent uploader should enforce regular-file checks, configured byte limits, request/response timeouts, HTTPS origin allowlisting, redirect restrictions, response schema validation and temporary-file cleanup. It should not log upload tokens or signed URLs.

### V2 latest commit

Commit `91486df17cf8` changes the URL uploader host from `eliteprotech-url.zone.id` to `url.eliteprotech.site`. It does not add a user-facing command or API contract. The endpoint migration should be treated as a provider change requiring independent availability and security checks.

### V1 latest visible commit

The latest inspected V1 commit `cb8ea6ffd691` migrates several integrations to `api.eliteprotech.site`, including TikTok search/stalk, MediaFire, AI text, lyrics, insult, screenshot, Bible, Spotify, Pinterest, image search, OCR, image enhancement and background removal. It adds no new command names in that commit. Existing provider routes need per-endpoint timeout, response-size, content-type and destination validation before any analogous integration is considered.

## Feature selection shortlist

| Candidate | Value | EPHENYX conditions |
|---|---|---|
| Polls | High | Native poll payload; question/option limits and tests |
| Hashing | High | Streaming digest; bounded input; SHA-256 default |
| Join approval | High | Admin checks, explicit confirmation, bounded batches |
| Notes | High | Per-user/chat scope, retention and clear/delete controls |
| Pin/unpin | High | Group admin and bot-admin checks; replied-to message only |
| Disappearing messages | Medium | Explicit duration selection; never silently enable |
| Group settings | High | Per-group persistence and auditable individual toggles |
| Welcome/goodbye | Medium | Opt-in, bounded templates and mention safety |
| OCR/TTS | Medium | Provider isolation, consent, size/time limits |
| Image/audio/video transforms | Research | File signature checks, CPU/RAM/disk budgets, cleanup |
| Level/XP | Research | Atomic bounded storage, anti-farming and retention |
| Developer/resource search | Research | Curated sources, attribution, no arbitrary remote fetch |

## EPHENYX integration rules

- Preserve existing command UX, particularly `song.js`; do not rename commands or redesign responses without approval.
- Keep natural AI subordinate to explicit commands.
- Group AI must use mention/reply or a deliberate per-group opt-in; private AI requires per-sender opt-in.
- AI tools remain deny-by-default and individually allowlisted. Never expose owner/admin, pairing, session, filesystem, shell, eval or unrestricted network commands to the model.
- Tenant identity must come from authenticated server-side context, never message text.
- External media and upload providers require strict HTTPS host allowlists, timeouts, response-size caps and redirect revalidation.
- Do not copy upstream credentials, session-service assumptions, or dependencies without a separate compatibility and security review.

## Verification boundary

This document is a source audit only. It does not assert that any listed upstream feature is currently reliable, safe, available or compatible with EPHENYX. No upstream code or dependency was imported, and no bot UX or production configuration was changed.
