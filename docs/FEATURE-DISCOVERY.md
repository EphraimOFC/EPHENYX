# EPHENYX Feature Discovery

A curated capability inventory from the public EliteProTech V1/V2 source trees. This is a **selection document**, not a promise that these features are implemented in EPHENYX. We will re-engineer approved ideas with EPHENYX architecture, UX and security standards.

## Candidate features

### Group operations
- **Join approval controls** — enable/disable group member approval; inspect pending requests and approve/reject selected members or all.
- **Group settings panel** — central per-group settings and toggles.
- **Tag members** — targeted mentions, all-member mention, mention-to-message support.
- **Group descriptions and profile images** — update group description/photo with validation.
- **Pin/unpin messages** — pin replied-to messages with bounded durations.
- **Disappearing messages** — explicit off/24h/7d/90d controls.
- **Group invite utilities** — invite links and participant actions, with permissions and confirmation for bulk actions.
- **Anti-bot / anti-link / anti-badword / anti-call / anti-group** protection.
- **Auto-delete selected members** — user-configurable targets, clear/list controls; must be transparent and admin-gated.
- **Welcome/goodbye** — configurable messages and event handling.
- **Level/XP progression** — optional per-group XP, rank cards and leaderboard; require bounded storage, retention controls and private atomic persistence.
- **Status & channel utilities** — status events and channel reactions; opt-in and privacy-aware only.

### Media and download utilities
- **TikTok downloader** — URL validation, provider timeouts, media-type checks.
- **YouTube search and audio download** — search selection and validated audio response; use approved API only.
- **APK lookup/download** — only trusted source, malware scanning and explicit user consent.
- **Developer/resource search** — indexed discovery with source attribution.
- **Zip/resource search** — safe archive handling and size limits.

### Everyday tools
- **Polls** — question and multi-option poll creation.
- **Hashing** — SHA-256 by default, selectable supported algorithms, optional reply-to-file with strict size limit.
- **Image transformations** — flip/rotate, resize/HD, watermark, sticker and format conversions.
- **OCR / image text extraction** — reply to or send an image, extract readable text, and offer a copy button; provider, privacy, upload and size limits must be verified before adoption.
- **Audio conversions** — to audio, speed control and voice-note conversion; FFmpeg dependency health checks.
- **Video-note conversion** — square crop, short-duration limit and bounded processing.
- **Profile lookup** — group-visible profile info with privacy protections.
- **Link information** — safe URL metadata; block private/local network destinations to prevent SSRF.
- **VCF contact export** — only user-provided or consented contact details.
- **Uptime and ping** — health, latency and uptime reports.
- **Repository information** — repo metadata and update status.
- **URL tools** — validate, inspect and normalize URLs; never fetch arbitrary private network targets.
- **View-once/media utilities** — excluded from default shortlist due privacy and platform consent concerns; revisit only with explicit lawful use, consent and safeguards.

### AI
- **Chatbot modes** — DM, mention/reply-only groups, opted-in group mode, off; default should be private/mention-only, never global group auto-response.
- **Provider-backed AI** — clear timeouts, bounded fallback, quotas, graceful error handling.
- **Memory controls** — tenant/user/chat isolation, clear-memory command, retention limits and transparent opt-in.

## Suggested first selection

1. Join approval + pending request management
2. Poll
3. Hash
4. Disappearing messages
5. Pin/unpin
6. Tagall with mention/reply message
7. Group settings dashboard
8. Welcome/goodbye
9. Anti-link and anti-badword configurable protections
10. Image/audio conversion utilities
11. YouTube search/download via EPHENYX APIs
12. TikTok download via EPHENYX APIs
13. Ping/uptime/health
14. AI mention/reply mode
15. AI memory controls
16. OCR/image text extraction through a reviewed provider

## Engineering rules

- Preserve existing command names, response layouts and command behavior unless a change is explicitly approved.
- Use EPHENYX-native premium design; no copied layouts/branding.
- Group admin and bot-admin checks must be explicit.
- Bulk actions require limits and clear confirmation.
- API calls require allowlisted destinations, timeout and response-size limits.
- Validate file signatures, content type and size; scan untrusted uploads before serving or executing.
- Never execute uploaded code on the API host. Cloud runtime must be isolated with CPU/memory/network controls.
- No credentials in source; tenant context must be cryptographically authenticated.
- Test new features and report CI accurately.

## Source trees

- EliteProTech V1: https://github.com/EliteProTech/ELITE-PRO-V1
- EliteProTech V2: https://github.com/EliteProTech/ELITE-PRO-V2

V2 tree review confirmed the plugin families listed above. The feature names are derived from repository paths and inspected source files; each feature needs compatibility review before implementation.


## V1 command inventory (path-verified)

EliteProTech V1's single `ElitePro.js` handler contains a broad command set. This inventory is categorized for selection; it is not a direct implementation plan.


### Search, downloads and media
- TikTok: `tiktok`, `tiktoksearch`, `tiktokstalk`
- YouTube/media: `play`, `ytmp3`, `video`, `ytmp4`, `yts`, `ytsearch`, `lyrics`, `song`
- Spotify: `spotifysearch`, `sps`, `spotify`, `splay`
- Other media: `mediafire`, `pinterest`, `wallpaper`, `hdwallpaper`, `anime`, `fetchimg`, `fetchvid`, `fetchvideo`, `fetchaud`, `fetchaudio`, `shazam`

### AI and generation
- Chat: `gpt`, `ai`, `chatgpt`, `chatbot`, `gemini`
- Image tools: `flux`, `image`, `img`, `removebg`, `ocr`, `img2txt`, `hd`, `remini`, `enhance`, `upscale`, `toanime`, `animeavatar`
- Audio generation: `musicgen`, `aisong`, `elevenlab`
- All-in-one: `aio`

### Group and automation
- Group admin: `tagadmin`, `demoteall`, `promoteall`, `kickall`, `addall`, `groupsettings`, `gcalert`
- Automation: `welcome`, `here`, `autoreact`, `auto_react`, `antilink`, `antidelete`, `anticall`, `autolikestatus`, `autoviewlike`, `setlikestatus`
- Status: `statusd`, `story`, `fakeigstory`, `igstory`

### Utilities, contacts and information
- `ping`, `alive`, `test`, `readmore`, `define`, `google`, `gitclone`, `npm`, `npmdownloader`, `npmdownload`, `npmdl`, `fetch`, `update`, `ssweb`, `screenshot`, `shorturl`, `tiny`, `tourl`, `tempurl`, `catbox`, `url`, `imgbb`, `get`, `jid`, `lid`
- Contacts: `savecontact`, `svcontact`, `vcf`, `sendcontact`, `sencontact`, `contacttag`, `contag`
- Notes: `note`, `listnote`, `deletenote`
- Translation/voice: `translate`, `trt`, `tts`

### Entertainment and community
- `quotes`, `fact`, `truth`, `8ballpool`, `stickkill`, `animeblush`, `animewave`, `animesmile`, `animepoke`, `animewink`, `animebonk`, `animebully`, `waifu`, `neko`, `loli`, `flirt`, `insult`, `pickupline`, `wasted`
- Religious resources: `bible`, `quran`

### Owner / maintenance — restricted
- `disable`, `save`, `clearchat`, `eval`, `ev`, `create`, `firelogo`, `cloud`
- Restricted actions are not candidates for import without a threat model, permissions review, audit logging and explicit owner controls. Arbitrary code execution and unsafe remote fetches are excluded from EPHENYX implementation.

## Review note

The V1 command names were extracted from the source handler. V2 source inspection confirmed examples of join approval, disappearing messages, pin/unpin, polls, hashing, TikTok and YouTube download, chatbot modes, Tic-Tac-Toe and group member tagging. Commands may be provider-dependent, outdated, or unsafe; source existence is not proof of current functionality. We will validate each selected feature before implementation.


## Implementation selection board (reviewed source examples)

The first source-code review confirmed these practical design details:

| Feature | Source behavior verified | EPHENYX recommendation |
|---|---|---|
| `tagall` | Resolves group participant IDs, deduplicates mentions, supports quoted text and admin/bot-admin gates | Keep mention cap and rate-limit; allow quoted-message tagging and optional custom header |
| `poll` | Splits a question and options; single-choice poll payload | Add option-count/length validation and selectable-count support; use WhatsApp native poll |
| Join approval | Lists pending requests, resolves target aliases, supports approve/reject, and requires a second confirmation for bulk-all | Adopt bounded batches, safety delay, confirmation phrase, clear result summary |
| Group settings | Central setting command is present in V1 command inventory | Build an EPHENYX settings view; each toggle must explain state and persist independently |
| Pin/unpin | V2 source path confirmed | Require bot-admin and group-admin; pin replied-to message and display duration |
| Disappearing messages | V2 source path confirmed | Explicit values only (off/24h/7d/90d); no silent enablement |
| Hash | V2 source path confirmed | SHA-256 default; only accept bounded file sizes and explain output |
| Video note | V2 source path confirmed | Cap input duration and size; check FFmpeg availability before processing |

### Suggested command rollout (not yet implemented)

**Tier I — low-risk / everyday utility:** `poll`, `hash`, `ping`, `uptime`, `repo`, `translate`, `note`, `listnote`, `deletenote`, `vcf` (user-supplied contacts only).

**Tier II — admin conveniences:** `tagall`, `pending`, `approve`, `reject`, `joinapproval`, `pin`, `unpin`, `ephemeral`, `groupsettings`, `welcome`, `goodbye`, `antilink`, `antibadword`. All admin features need permission checks, anti-abuse limits and tests.

**Tier III — provider-dependent media:** `tiktok`, `play`, `ytsearch`, `ytmp3`, `ytmp4`, `convert`, `videonote`, `sticker`, `ocr`, `removebg`, `upscale`. Implement only against maintained EPHENYX endpoints, not scraped or arbitrary APIs; display provider errors cleanly and set timeouts/size limits.

**Excluded from automatic porting:** `eval`, `shell`, arbitrary `fetch`, mass kick/add/promote/demote, unconsented contact harvesting, view-once bypass, and bulk status/channel actions. These require separate owner/security review and are not part of the default feature shortlist.

No command is being added to a bot by this document. The shortlist remains a source-informed proposal for user selection; designs and command UX will be EPHENYX-native.


## Source-code audit — EliteProTech V2 (2026-11-23)

A focused path/source review of the V2 group and tools plugins confirms these implementation details and safety gaps:

| Feature | Source-verified behavior | EPHENYX guardrails |
|---|---|---|
| Join approval | `pending` lists up to 50; approve/reject can select mentions, quoted users or number arguments. `all` requires an explicit `confirm` argument and runs sequentially through the safety-delay helper. | Require group admin and bot admin; bounded batches, per-target results, explicit confirmation and audit log. |
| Join-approval mode | `joinapproval on/off` toggles the group mode. | Explain setting state; persist per group; verify WhatsApp API success. |
| Disappearing messages | Explicit `off/24h/7d/90d` values. | Admin/bot-admin checks; no silent default; clear confirmation. |
| Pin/unpin | Reply-to-message pinning; pin durations `24h/7d/30d`. | Enforce admin/bot-admin permissions, duration allowlist and clear target confirmation. |
| Tagall | Resolves participants, deduplicates JIDs, uses quoted text or a custom message; admin/bot-admin gates are present. | Cap mentions and message length; throttle and warn before large groups. |
| Poll | Native WhatsApp poll with question, at least two options, single-choice payload. | Validate maximum option count/length and question size; support explicit selectable count only after UX approval. |
| Hash | Text/replied-text/file hashing; SHA-256 default; algorithm names checked against Node's supported hashes; file ceiling 25 MiB. | Keep default SHA-256, restrict algorithms to a documented allowlist, stream or size-check before download. |


These are source observations, not claims of live feature availability. No V2 code or design is copied. The EPHENYX shortlist remains unchanged pending user selection.


## Source-backed review

The detailed source review, implementation safety adaptations, tiers and exclusions are in [Feature review — 23 November 2026](./FEATURE-REVIEW-2026-11-23.md). This is a shortlist for selection only; no commands were added to PRO or OFC.


## Source update — 25 November 2026

The V1 source added a group level system in commit [bed443e](https://github.com/EliteProTech/ELITE-PRO-V1/commit/bed443e8e73c24a36218ddca7d4de6264b390ca6), backed by [lib/levels.js](https://github.com/EliteProTech/ELITE-PRO-V1/blob/11e74a7ed2b6aa72a98bf354339aa82728696a70/lib/levels.js). It provides admin-controlled `levelup on/off`, `level/rank/xp` cards and a top-10 `leaderboard/lb/top`. XP is group-scoped, randomized from 5–15 per counted message, with a 30-second per-user cooldown and quadratic level thresholds. The message tracker skips bot commands, reactions, protocol messages and the bot's own messages.

EPHENYX candidate: a clearly optional per-group progression feature. Before implementation, add a bounded group/user record policy, retention/reset controls, strict data-shape validation, mode-0600 atomic writes and a tested cooldown/anti-farming policy. The source uses a periodic JSON file flush but does not set restrictive file permissions explicitly or cap the stored group/user population.

The V2 source also received a reconnect reliability update in [commit 0f7c55b](https://github.com/EliteProTech/ELITE-PRO-V2/commit/0f7c55b41e9b3719de5ce3f2509f28f75b43e109): close old socket listeners, prevent duplicate reconnect timers, apply disconnect-aware exponential backoff and stop retrying after logout/session takeover. This is a useful engineering pattern, not a feature port; EPHENYX session semantics must be preserved.

V2's [play.js update](https://github.com/EliteProTech/ELITE-PRO-V2/commit/e6c0c8da7b547aaf6b0d310c594171d76ebf793c) now calls `api.eliteprotech.site/download/ytmp3`, checks the API status/format, requires an HTTPS download URL and validates audio signatures. The inspected implementation does not enforce a maximum downloaded byte count or revalidate each redirect target against a strict host allowlist. Treat this as provider-dependent reference only; do not copy it into EPHENYX song.js or change the existing song UX.


## Source update — 26 November 2026

The latest V1 commit [cb8ea6f](https://github.com/EliteProTech/ELITE-PRO-V1/commit/cb8ea6ffd6912eed159ce1d5225fa64f94a2345f) moves a broad set of existing integrations—including TikTok search/stalk, MediaFire, NoteGPT, lyrics, Bible, Spotify, Pinterest, image search, OCR, background removal and upscaling—from the previous `eliteprotech-apis.zone.id` host to `api.eliteprotech.site`. This is an API host migration, not a new command capability. It is not evidence that the new host has independent extraction implementations or guaranteed availability.

EPHENYX recommendation: keep provider endpoints behind our own API configuration, validate response schemas, cap response/download sizes, and use reviewed HTTPS hosts. Do not add direct EliteProTech API dependencies to either bot, and do not change the existing `song.js` command design.

The latest V2 commit [36a624f](https://github.com/EliteProTech/ELITE-PRO-V2/commit/36a624fc3f5d3b85b0adc9b1085640df7729a8fd) changes the main socket browser selection to Ubuntu Chrome for both new and registered sessions. The commit contains no explanation or test evidence for that behavioral change. It affects connection identity rather than adding a user feature; do not copy it into EPHENYX without a controlled pairing/reconnect test for each account type.

The V2 reconnect refactor [0f7c55b](https://github.com/EliteProTech/ELITE-PRO-V2/commit/0f7c55b41e9b3719de5ce3f2509f28f75b43e109) remains a useful engineering reference: close old socket listeners, prevent duplicate reconnect timers, apply disconnect-aware exponential backoff, and stop retrying after logout/session takeover. Any adaptation must preserve EPHENYX session directories and current recovery-handler behavior.


## Latest EliteProTech source snapshots (reviewed 2026-11-27)

- **V1** main commit `cb8ea6ffd6912eed159ce1d5225fa64f94a2345f` (2026-11-26): the latest commit changes 45 endpoint references in `ElitePro.js` from the old API host to `api.eliteprotech.site`. This is an API-host migration, not a new command feature. Provider availability/response compatibility was not live-tested.
- **V2** main commit `b64cbe0267ceb0c9a2bd0b18b96e115bafe89ba7` (2026-11-27): adds `plugins/tools/ocr.js`. It accepts a reply/send image, caps the downloaded image at 20 MiB, calls an external OCR endpoint with a 90-second timeout, and offers a copy-text button. The plugin uploads the image to ImgBB first; external image retention is not documented in the source. The OCR route is hosted by EliteProTech, not the EPHENYX API.

### OCR adoption gate

The EPHENYX API main tree currently has no OCR route. Do not port this provider flow as-is: images leave WhatsApp and are uploaded to a third party, so retention/privacy must be verified and users must be informed. If selected, prefer a reviewed EPHENYX-owned endpoint or a vetted provider, explicit consent, allowlisted upload destination, MIME/signature checks, 20 MiB (or smaller) limit, bounded timeout/response size, and local temporary-file cleanup. The feature is a candidate only; no OCR command has been added.


## Source audit — EliteProTech V2 additional plugins (2026-11-27)

A further path/source review of the current V2 group and download plugins found these capabilities and limits:

| Plugin | Verified behavior | EPHENYX decision / safety notes |
|---|---|---|
| `participants.js` | Add, kick, promote and demote resolve mentioned/replied/numeric targets, deduplicate, and verify outcomes. Requests above 5 additions or 10 other participant actions require confirmation. | Candidate for admin convenience only; keep strict limits, confirmation, one-at-a-time delay, bot-admin checks and explicit result reporting. |
| `requests.js` | Pending requests are listed up to 50. Targeted approve/reject supported; bulk-all requires a reply confirmation within 60 seconds and is processed one request at a time with delay. | Strong candidate; add bounded batches and safe partial-failure summaries. |
| `antideleteuser.js` | Per-group list/add/remove/clear target settings; skips admins; target list capped at 50; admin and bot-admin gates. | Not a default candidate; needs clear consent, transparency, retention and abuse safeguards. |
| `groupsettings.js` | Central panel for group status, mute/info/member-add settings, welcome/goodbye, anti-link modes and anti-bot/badword/status settings. Warning limits are bounded 1–10. | Useful settings-panel reference; rebuild native EPHENYX UI and verify each persistence toggle independently. |
| `download/play.js` | YouTube search/link resolution; provider API timeout 90s; returned download URL must be HTTPS and rejects localhost/numeric IP/colon hosts; MP3 signature/size check; final fetch allows up to 5 redirects and 180s. | Do not copy provider integration. URL check is not a full hostname allowlist or DNS/private-network defense; redirects and returned host need strict controls in our own API. |
| `owner/crm.js` | Owner-only `.getmsg` exports a quoted message payload up to 5 MB; `.try` replays the exported payload and relay nodes. It blocks protocol messages and verification metadata but can still reproduce interactive/business message structures. | Excluded: message replay can impersonate or reproduce interactive payloads and bypass ordinary UX/consent expectations. No port. |

### Updated feature shortlist

Add **bounded participant administration** (targeted add/kick/promote/demote with confirmation and outcome verification) as a Tier II option. Bulk join approval remains a strong Tier II candidate. Keep targeted auto-delete and message export/replay excluded pending separate consent/security review.

These are source observations, not claims that upstream APIs/providers are reliable or currently functional. No EPHENYX commands were added.


## Source audit — EliteProTech V1/V2 current snapshots (2026-11-28)

The current public source heads were rechecked before updating this inventory:

- **V1** main: [`cb8ea6ffd6912eed159ce1d5225fa64f94a2345f`](https://github.com/EliteProTech/ELITE-PRO-V1/commit/cb8ea6ffd6912eed159ce1d5225fa64f94a2345f), pushed 2026-11-26.
- **V2** main: [`2120ad8945c8af67f7a256845d73e8cc1ad6e58f`](https://github.com/EliteProTech/ELITE-PRO-V2/commit/2120ad8945c8af67f7a256845d73e8cc1ad6e58f), pushed 2026-11-28.

### New source observations

| Source | Verified behavior / finding | EPHENYX decision |
|---|---|---|
| V1 root `.env` | A file named `.env` is tracked in the public V1 repository tree. Its contents were deliberately not fetched or reproduced during this audit. | Treat as a credential-exposure risk until the owner verifies it contains no live values. Rotate any credentials that were ever valid; keep secrets out of source history. |
| V1 `lib/levels.js` | Group-scoped XP, randomized 5–15 XP per eligible message, 30-second per-user cooldown, quadratic thresholds, level cards and top-10 leaderboard. JSON state is periodically flushed through a temporary file. | Optional Tier III community feature. If selected, add group/user caps, retention/reset controls, strict data-shape validation, file permissions and deterministic anti-farming tests. |
| V2 `plugins/tools/viewonce.js` | `.once`, `.vo` and `.sendonce` send media supplied by the user or selected through a reply as a new view-once message. | This is a *send-as-view-once* utility, not restoration of someone else's view-once media. It does not solve WhatsApp placeholder delivery and must not be represented as an anti-view-once bypass. |
| V2 `plugins/owner/fetch.js` | Owner-only fetch resolves DNS, rejects several private/local address ranges, revalidates redirect destinations, caps redirects at 3 and response size at 25 MiB. | Do not copy as-is. The request does not pin the validated DNS answer to the outbound connection, leaving a DNS-rebinding window; the address-range checks also need a complete special-use IPv4/IPv6 policy. Keep EPHENYX URL fetching behind a strict allowlist and network egress controls. |
| V2 `plugins/tools/hash.js` | SHA-256 default and selectable Node hash names; replied-file limit is checked after `download()` has already buffered the file. | Keep the 25 MiB ceiling or lower it, but enforce it during download/streaming before allocating the full buffer. Use a narrow documented algorithm allowlist. |
| V2 `plugins/tools/poll.js` | Native single-choice poll with a question and at least two non-empty options. No explicit maximum option count or text length appears in the inspected handler. | Candidate Tier I utility; add question/option length and count validation before sending. |
| V2 `plugins/group/requests.js` | Targeted approval/rejection supports mentions, quoted senders and numeric inputs; bulk-all requires a reply confirmation and processes one at a time. The local identity comparison uses the JID portion before `@`. | Strong Tier II candidate, but implement canonical PN/LID identity resolution rather than comparing only local parts. Keep explicit confirmation, delay and per-target outcomes. |

### Updated shortlist notes

- Keep **poll**, **hash**, **join approval**, **group XP/leaderboard** and **send-as-view-once for user-supplied media** as distinct candidates with the guardrails above.
- Keep arbitrary owner URL fetch excluded until a complete DNS/IP/redirect policy and pinned egress implementation exists.
- Do not treat the V2 `.once` command as a way to recover another person's view-once message. WhatsApp's linked-device placeholder limitation remains separate.
- No command was imported into PRO or OFC. Existing command UX and `song.js` remain untouched.

These observations are source-level only; upstream provider availability and live WhatsApp behavior were not tested.
## Source update — EliteProTech latest commits (2026-11-28)

The latest V1/V2 commits were inspected beyond the earlier feature inventory:

- **V1** [cb8ea6ffd6](https://github.com/EliteProTech/ELITE-PRO-V1/commit/cb8ea6ffd6912eed159ce1d5225fa64f94a2345f) only migrates existing TikTok, MediaFire, NoteGPT, lyrics, Bible, Spotify, Pinterest, OCR and image-tool calls to api.eliteprotech.site. This adds no new command capability and is not evidence of live provider compatibility.
- **V2** [2120ad8945](https://github.com/EliteProTech/ELITE-PRO-V2/commit/2120ad8945c8af67f7a256845d73e8cc1ad6e58f) normalizes the session path once before checking and opening Baileys credentials. It also adds a 2.5-second bounded wait for group metadata lookups, shares in-flight requests, and falls back to cached metadata when a lookup is slow or fails. This is a useful reliability pattern for EPHENYX: bounded waits, request coalescing and stale-cache fallback without changing session identity or credential directories. One caveat: its timeout returns a cached fallback but leaves the in-flight map entry until the original promise settles; if the underlying request never settles, later callers can keep waiting on the same stuck promise. A production adaptation must remove timed-out entries with an identity check and retry safely, or use an abortable request.
- **V2** [6a578bc964](https://github.com/EliteProTech/ELITE-PRO-V2/commit/6a578bc9647f53c71d6f9c67bddbd6c4e4e993fc) adds saudio/stickeraudio: a five-minute visual/audio session that creates a sound sticker or video from user-supplied media. The source uses FFmpeg, 15 MiB visual and 16 MiB audio ceilings, a 300-second video ceiling and a 120-second conversion timeout. This is a Tier III candidate only; FFmpeg CPU/RAM cost makes it unsuitable for automatic import into constrained bot hosts without profiling and a separate processing worker.
- **V2** [f471461404](https://github.com/EliteProTech/ELITE-PRO-V2/commit/f471461404733555e2c9a06083fa3ce167416fcf) improves owner fetch MIME detection by checking file signatures before trusting the response header or filename. Its DNS validation/redirect checks remain incomplete against DNS rebinding because the validated address is not pinned to the outbound connection. Keep arbitrary URL fetch excluded; signature detection is a useful secondary validation layer, not a substitute for network isolation.

### Current shortlist impact

- Add bounded group-metadata lookup/cache as an engineering pattern, not a user-facing command.
- Keep saudio as an optional media-processing candidate, pending resource profiling and isolated-worker design.
- Add file-signature-first MIME detection to the safe upload/download design checklist.
- No new V1 feature was found in its latest commit; it is an endpoint migration only.
- No upstream code or design was copied. Existing EPHENYX command UX and song.js remain unchanged.
## Source update — 29 November 2026 (V2 review)

Reviewed the latest V2 commits, including [myfunc.js](https://github.com/EliteProTech/ELITE-PRO-V2/commit/14b6893f7c519258eb61ef788196f3109cf4aff4), [index.js](https://github.com/EliteProTech/ELITE-PRO-V2/commit/4db49e1e2dde68d619913399bbb1529c30282412), [autopresence.js](https://github.com/EliteProTech/ELITE-PRO-V2/commit/d52eae11b532b7546606e552a935719332410537), and [statuslistener.js](https://github.com/EliteProTech/ELITE-PRO-V2/commit/51fbe6b820b79d1731d22cb07d269c68ad051bdb).

- **Owner-list cache behavior:** V2 replaces its mtime-based owner-list cache with a synchronous read/parse on every call, retaining the last known list if reading/parsing fails. This favors freshness but adds disk I/O to every caller and should be benchmarked before copying. EPHENYX should retain bounded, change-aware caching.
- **Auto-presence event scope:** the `messages.upsert` handler removes the `type === 'notify'` gate. It now considers all upsert batches (including append/history categories), then filters bot/status/newsletter/protocol/stub messages and deduplicates by chat within the batch. This may emit typing/recording presence for historical or appended messages when global auto-presence modes are enabled. Do not adopt without explicit event-type filtering and tests.
- **Auto-view/like-status event scope:** the status listener also removes the `type === 'notify'` gate. It now schedules status read/like actions for status upserts regardless of upsert type. It retains a 2-second debounce and bounded 1-hour processed/deleted caches (1,000 each), but may process historical/appended statuses when enabled. EPHENYX should keep this opt-in and only process the intended live-notify event category, unless the user explicitly chooses another behavior.
- **URL/file helper safety:** the inspected V2 `getFile` helper accepts arbitrary HTTP(S) URLs and buffers the full response via `arrayBuffer()` without an explicit timeout, byte limit or strict destination/redirect allowlist. This is an SSRF and resource-exhaustion risk when called with untrusted URLs. Do not copy this helper as-is.
- **Browser identity change:** the prior Ubuntu Chrome selection remains a connection-identity change, not a feature. No test evidence was included in the source commit; not adopted.

These are source observations only. No commands or UX were copied, and the existing EPHENYX song.js design remains unchanged.


## Source update — 1 December 2026

Latest source revisions rechecked:
- EliteProTech V2: [`14b6893`](https://github.com/EliteProTech/ELITE-PRO-V2/commit/14b6893f7c519258eb61ef788196f3109cf4aff4) (29 Nov), plus [`4db49e1`](https://github.com/EliteProTech/ELITE-PRO-V2/commit/4db49e1e2dde68d619913399bbb1529c30282412), [`d52eae1`](https://github.com/EliteProTech/ELITE-PRO-V2/commit/d52eae11b532b7546606e552a935719332410537), and [`51fbe6b`](https://github.com/EliteProTech/ELITE-PRO-V2/commit/51fbe6b820b79d1731d22cb07d269c68ad051bdb).
- EliteProTech V1: [`cb8ea6f`](https://github.com/EliteProTech/ELITE-PRO-V1/commit/cb8ea6ffd6912eed159ce1d5225fa64f94a2345f) (26 Nov).

### Newly verified implementation and safety findings

| Source change | Observation | EPHENYX recommendation |
|---|---|---|
| V2 `lib/myfunc.js` owner lookup | Replaced mtime-based cache with synchronous JSON read on every owner lookup; keeps the last known list if read/parse fails. | Preserve a validated change-aware cache to avoid repeated disk I/O. Treat malformed owner data as a monitored error, not a silent authorization source. |
| V2 `autopresence.js` | Removed the `type !== 'notify'` event filter. | Process live events only by default; avoid replay/history presence updates. |
| V2 `statuslistener.js` | Removed the `notify` event-type filter for auto-view/like status. | Keep status automation opt-in, live-event-only, and never apply it to historical sync. |
| V2 `index.js` | Always selects Ubuntu Chrome for registered sessions instead of conditionally using Android. No rationale or pairing test was attached. | Not adopted; browser identity is not a feature and should not change without protocol evidence. |
| V1 `ElitePro.js` | Latest commit moves existing TikTok/media/AI/lyrics provider calls to `api.eliteprotech.site`; it is a host migration, not a new command. | Do not depend on upstream hostname changes; EPHENYX API provider routing remains centrally configured and validated. |

The feature shortlist is unchanged. Optional level/XP progression remains a candidate only after group opt-in, bounded user/group storage, anti-farming cooldowns, retention/reset controls and private atomic persistence are designed. No bot command was imported, and song.js was not changed.


## Source update — 1 December 2026 (V1 leveling + V2 bounded-state review)

### V1 level commands and persistence

The current V1 handler exposes the following group-only commands:
- `.levelup on/off` — group-admin/group-owner/creator controlled, with status output.
- `.level`, `.rank`, `.xp` — show the caller's level or a mentioned/replied-to member's card; only when the group feature is enabled.
- `.leaderboard`, `.lb`, `.top` — top 10 group users; only when enabled.

The implementation in `lib/levels.js` grants 5–15 XP per eligible message, with a 30-second per-user cooldown, quadratic thresholds (100 × level²), and a level cap of 1,000. Commands are excluded from XP. Group/user state is kept in memory and periodically flushed to JSON.

**EPHENYX candidate:** Optional per-group progression, with group admin enable/disable, member rank cards and a top-10 leaderboard. Before implementation, enforce bounded group/member population, retention/reset controls, atomic private writes, strict schema validation, and deterministic anti-farming tests. The source has no population cap and does not explicitly set restrictive file permissions.

### V2 bounded caches and status automation

- `lib/myfunc.js`: group metadata cache is bounded to 500 groups and 5-minute TTL; lookup wait is bounded to 2.5 seconds, in-flight lookups are shared, and cached metadata is used when the request is slow/fails. LID mapping cache is bounded to 5,000 entries/30 minutes; message cache to 2,000; contact cache to 5,000; chat cache to 1,000. This is a useful engineering pattern. A timeout fallback must not leave a permanently pending request entry; EPHENYX should remove timed-out entries safely and support retry/abort.
- `autopresence.js`: sends recording/typing presence for eligible chats, skips status/newsletter/fromMe/protocol/stub events, and deduplicates per chat in one batch. It is controlled by global auto-presence flags and has no per-chat scope in this handler. EPHENYX should keep it off by default, live-event-only, and offer per-chat controls rather than broad automatic presence.
- `statuslistener.js`: optional auto-view/auto-like; 2-second debounce, deleted-status cancellation, 1-hour dedup TTL and 1,000-entry bounds. It is sensitive automation. EPHENYX should require explicit opt-in, restrict to live status events, and respect deletion before processing.
- `lib/myfunc.js` file fetch helper buffers HTTP(S) responses before applying a 100 MiB limit, without explicit timeout or strict destination/redirect allowlisting. This is an SSRF/resource-exhaustion risk. Do not copy; enforce destination allowlist, DNS/IP policy, redirect checks, timeouts and streaming size limits in our API.

The V1 handler also contains a hard-coded external GIF-provider API key. Its value is not reproduced. Treat it as exposed upstream and do not copy any credential or provider endpoint into EPHENYX.

No commands or UX were imported. The feature shortlist is unchanged; level/XP remains optional Tier III community feature. Existing EPHENYX command UX and `song.js` remain untouched.

## Source update — EliteProTech latest commit (2026-12-01)

Latest source snapshots reviewed:
- V2: [b73eed220f](https://github.com/EliteProTech/ELITE-PRO-V2/commit/b73eed220f5279f3f1c03ac2c0d32451858bc762).
- V1: [cb8ea6ffd6](https://github.com/EliteProTech/ELITE-PRO-V1/commit/cb8ea6ffd6912eed159ce1d5225fa64f94a2345f); the latest commit is still an API-host migration, not a new command capability.

### New V2 observations

| Source | Verified behavior | EPHENYX recommendation |
|---|---|---|
| V2 event dispatch (index.js) | messages.upsert is dispatched without the prior notify-only gate. The auto-presence plugin now explicitly returns unless type is notify, but the status listener still does not filter the upsert type before auto-view/auto-like processing. | Keep presence and status automation live-event-only by default. Add tests for notify, append/history and status deletion. Never enable status automation globally without explicit opt-in. |
| V2 owner cache | Owner-list cache uses file mtime and an explicit refresh after owner add/delete. This avoids repeated synchronous JSON parsing when unchanged. | Useful pattern: validated cache, change-aware refresh, and mutation hooks; avoid silent malformed-file fallback for authorization. |
| V2 fatal process handlers | Unhandled rejection/exception handling now uses a guarded fatal-exit path rather than merely logging and continuing. | Good reliability pattern only if the process supervisor restarts safely and session state remains intact; verify graceful shutdown and retry behavior. |
| V2 saudio resource bounds | Adds at most 8 visual sessions, 48 MiB aggregate visual session buffers, and 2 concurrent processing jobs. Existing processing still depends on FFmpeg and media buffering. | Candidate media utility, but profile CPU/RAM on constrained bot hosts; prefer isolated processing workers and streaming limits. No automatic import. |

### Security note

The latest source still contains generic HTTP(S) file-fetch helpers that buffer response bodies and lack a strict destination/redirect allowlist. Do not copy them into EPHENYX. Use the EPHENYX API gateway with destination allowlisting, DNS/IP policy, redirect revalidation, timeouts, and streaming byte limits.

The shortlist remains unchanged. No command or design was imported, and existing EPHENYX song.js behavior is untouched.



## Source delta review — 2026-12-02

The latest upstream revisions were checked directly rather than treating the earlier audit as current.

- **EliteProTech V2** at `ee466e2987f43f1acbff74d69c519b962d1d18e8` changes only the YouTube search result caption numbering in `plugins/search/ytsearch.js` (removes the period after the index). This is a presentation-only change, not a new feature or API capability. EPHENYX should keep its own result formatting.
- **EliteProTech V1** at `cb8ea6ffd6912eed159ce1d5225fa64f94a2345f` migrates the TikTok search/stalk, MediaFire download and AI note endpoints from the older `eliteprotech-apis.zone.id` host to `api.eliteprotech.site`. This is an upstream endpoint migration, not a new feature. EPHENYX should continue using its own API endpoints and strict host allowlists rather than depending on these upstream URLs.
- The V1 repository root contains a tracked `.env` file. Its contents were deliberately not inspected or copied. Treat tracked environment files in source repositories as potentially sensitive; do not import them into EPHENYX, and have the source maintainer review/remove any real credentials and rotate them if they were exposed.

No new feature was selected from this source delta. The existing candidate shortlist remains unchanged.


## Source delta review — 2026-12-07

Latest upstream heads were rechecked against GitHub commit metadata.

- **EliteProTech V1** remains at `cb8ea6ffd6912eed159ce1d5225fa64f94a2345f` (2026-11-26). Its latest visible source history still centers on the existing level/XP command implementation and prior provider-host migration; no newer user-facing capability was identified in the current five-commit history.
- **EliteProTech V2** latest commit: [`6dfd7fbc`](https://github.com/EliteProTech/ELITE-PRO-V2/commit/6dfd7fbc828cc6b317d23dbfbdefbe34de8f6dd2) (2026-12-07). The commit changes `ElitePro.js` credential persistence to call `saveCreds()` first and attempt a temporary-file fallback if it throws, while the fallback's own failure is silently swallowed. It also upgrades Baileys from 7.0.2 to 7.1.1 and Sharp from 0.34.5 to 0.35.6.
- The V2 commit is reported by GitHub as **unsigned**. That is provenance metadata, not proof of malicious code, but it means the change does not have a verified commit signature in the returned metadata.

### EPHENYX assessment

- The Baileys/Sharp upgrades are dependency changes, not a feature to copy. Evaluate them in an isolated dependency branch with lockfile review, install scripts, protocol regression tests and separate PRO Android / OFC SMB pairing tests before considering adoption.
- Credential persistence must never fail silently. If both the primary save and fallback fail, surface a bounded, sanitized health error and stop treating the session as safely persisted; do not log credential material.
- No new command capability was selected from this V2 delta. The existing shortlist remains unchanged.
- The V1 level/XP feature remains an optional Tier III candidate only, with per-group opt-in, bounded state, retention/reset controls, atomic private writes and anti-farming tests.

This is a source-level review only. No upstream dependency, credential handler, command or design was copied into EPHENYX. Existing `song.js` behavior remains untouched.



## Source delta review — 2026-12-08

Reviewed the two latest EliteProTech V2 commits after the 2026-12-07 snapshot. The range from `6dfd7fbc` to `bc6f0829` contains two commits and changes only `ElitePro.js` and `README.md`.

- **Health listener retry removal:** V2 removes `healthServerRetryTimer` and the one-second retry after `EADDRINUSE`. If another process temporarily owns the configured health port at startup, this worker no longer retries that listener. EPHENYX should retain bounded retry/backoff for transient bind conflicts and expose readiness failure distinctly from WhatsApp connection state.
- **Deployment guidance removed:** the README removes its guidance for restoring environment defaults from `settings.json`, persistent `database/` storage via `BOT_DATA_DIR`, preserving the complete Baileys `session/` directory (not just `creds.json`), and the `/readyz` health endpoint. This is a documentation regression for self-hosted users. EPHENYX CLOUD should document persistent volumes and readiness probes explicitly.
- **No new user-facing command or API capability** was added in this two-commit range. These are reliability and documentation changes, not feature candidates.
- The latest V2 head `bc6f0829` is reported as unsigned in GitHub commit metadata. This is a provenance observation, not a finding that the code is malicious.

### EPHENYX decisions

1. Keep bounded health-listener retry and test temporary port conflicts.
2. Preserve full session-directory persistence; never assume `SESSION_ID` alone restores all Signal keys.
3. Keep `/readyz` separate from liveness and require readiness to reflect actual dependency state.
4. Add persistent-volume, backup and restore requirements to CLOUD's hosting checklist.
5. Do not copy dependency or session-handler changes without isolated Node/Baileys and device-specific pairing tests.

No upstream code, dependency, credential or command UX was copied. No EPHENYX bot source or `song.js` was changed.
