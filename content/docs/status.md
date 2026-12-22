---
title: Status
description: What has been verified with real clients and what is still pending.
---

Passing automated tests is not the same as working in a real game client. This page separates the two.

## Verified by real play

- **stable and lazer**: sign-in, score submission, replay retrieval and chat.
- **lazer multiplayer**: room creation and playing a round.
- **Website**: registration, beatmap search and download, scores, profiles and rankings, checked by hand; chat, notifications and the admin tools are covered by automated browser tests.

## Covered by automated tests only

- Weekly Stardust rewards: database/router tests cover eligibility, replay play-time bounds, once-per-week claims, concurrent purchase accounting, retry idempotency, catalog revisions, ownership, authorization revocation and audit rollback. Browser tests cover missions, exchange, equipment, public profile/player-card cosmetics, management, account isolation and English/Traditional Chinese/Japanese phone layouts. Three weekly missions pay 20 Stardust each; the week begins Monday 00:00 Asia/Taipei. Staff with `rewards.manage` manage the initially empty catalog. Titles and avatar frames have no gameplay effects. Deployment and rewards earned through real stable/lazer sessions remain pending.
- Website identity previews and uploaded frame artwork: public player-card lookups expose only presentation fields and equipped cosmetics, with batches bounded to 60 supplied IDs and restricted players omitted. Desktop avatar/name links open a cursor-adjacent card after a short hover; touch links navigate directly. Frame uploads require `rewards.manage`, a matching revision and a bounded static transparent PNG/WebP; canonical immutable PNGs preserve alpha. Browser tests cover hover timing, edge placement, stale responses, interaction, touch navigation and shared-avatar rendering; PostgreSQL tests cover public privacy, image validation, revision races, authorization and rollback. Real deployment verification remains pending.

- stable encrypted score submission and replay binding.
- Markdown/BBCode format persistence for biographies, announcements and nomination/review reasons, including safe rendering and visual/source/preview editing. Raw HTML is not executed and remote images are not automatically loaded. Existing content defaults to Markdown. User renames use a seven-day cooldown; staff exemption and 90-day old-name reservations remain unchanged.
- Historical official difficulty imports may omit `BeatmapID` and `BeatmapSetID`. Only the authenticated official API plus an exact original-file checksum and matching ruleset establish the canonical IDs in that case. Supplied IDs, including malformed or mismatched values, remain strictly checked. Original `.osu` bytes are never rewritten. Covered by resolver integration tests; affected real-client plays require deployment verification.
- Player replay resubmission: bounded `.osr` parsing and decompression, account and map binding, atomic private replay storage, idempotent retries and mandatory staff review. Offline lazer IDs are accepted only by the manual-review parser; native publication continues to require strict identity binding. These summaries are claims, not gameplay verification. Failed native replay accuracy falls back to legacy judgement counters when the partial maximum cannot be reconstructed. Resubmissions retain stable/lazer client identity and separate `submission_origin=replay`; normal native publication cannot approve them.
- Relax (RX) partitions, pp calculation and score conversion.
- Room score tokens, rounds and recovery after restart.
- Launcher guard, recovery and compatibility checks.
- Transfiguration on lazer `2026.1005.1`, `2026.1215.0` and `2026.1222.0`: one DLL, compiled against the oldest, passes its contract checks on all three official Windows builds. The unmodified game was also started without a window with the DLL in `rulesets`: the server setting, sign-in with a saved session, separation of official and private sign-in data, and the return to the official servers for a missing, invalid or incompatible setup all pass against a local test server.
- Unlisted players: removed from pp, country, playtime, top-play and beatmap rankings and from rank history on the website, stable and lazer, with permission checks. Sign-in, score submission and profiles stay available.

## Not verified yet

- The directly installed DLL, and any lazer release after `2026.1005.1`, with a visible game window: manual sign-in, play and score submission.
- Spectating on stable and lazer.
- Private messages in the game client.
- Replay playback inside the game.
- Launcher logout, restart and bridge clean-up as a full player checklist.
- Rooms: if a player quits mid-round, lazer still tries to submit that round and logs `room_score_token_revoked`. This is expected: aborted rounds are intentionally rejected and it does not affect scores.

## Release

- The launcher package is an **unsigned Debug build**. A signed Release build, a published release, signing keys and independent update feeds for the launcher and bridge are still to do.
- Release builds of the Rust workspace on Windows currently fail with a build-script error (Windows error 5, cause unknown). Debug builds and the Docker images are unaffected.
- Source is available on GitHub; verification from a fresh recursive clone remains pending.

## Reporting a problem

Include the client (stable or lazer), its exact version, the time, and for lazer the latest `runtime.log` and `network.log` with query strings removed.
