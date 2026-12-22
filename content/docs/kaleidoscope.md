---
title: Kaleidoscope launcher
description: What the launcher does, how it handles lazer data, and how to build it.
---

Kaleidoscope is a Windows GUI launcher. It starts stable or lazer against your server, and shows status. Players who do not want a launcher can [install the DLL directly](./connecting-players.md).

## Server URL

Players enter an HTTPS base URL such as `https://your-illyaverse.example`: a full ASCII DNS name with no credentials, path, query or fragment. IP addresses, single-label hosts, trailing dots and `ppy.sh` names are rejected. lazer may use a custom HTTPS port; stable always uses 443, so the launcher disables stable for other ports.

The URL is captured at launch. Changing it affects the next launch only. Any lazer release can be started; one that was not tested is labelled. If the bridge is missing, cannot protect the game or the connection fails, the launcher stops; it never switches to the official servers.

## lazer data

- The launcher reuses the installed game's beatmap library (`client.realm`, `files`) and game settings (`game.ini`). It detects normal, portable and `storage.ini` locations and stops if it cannot confirm one safely, rather than creating an empty library.
- Only seven sign-in values are stored separately, in `auth.illyaverse.json` in the same data folder and keyed by server origin: `Username`, `Token`, `SaveUsername`, `SavePassword`, `WasSupporter`, `UserOnlineStatus`, `PMFriendsOnly`. Switching servers never reuses another server's token.
- One lazer data folder supports one running game. The launcher closes the selected install first and refuses other detected lazer processes.

## Linux

The launcher also runs on Linux x64, for lazer only. It hosts the installed game with its own `libhostfxr.so`, tracks the process through `/proc` and keeps its data under `$XDG_DATA_HOME` (`~/.local/share`). Choose the lazer `osu.AppImage` (run `chmod +x` on it first); it is extracted once into the launcher's private folder, and an extracted install also works. osu!stable is not supported. The GUI needs GTK 3 and WebKitGTK 4.1.

This build is experimental. The host (hostfxr and startup hook) and the process handling are covered by tests on Linux, but it has not been run against a real game yet.

## Clean-up

The bridge runs from the launcher's own folder, so nothing is left in the game after it closes. Earlier versions copied the DLL into `rulesets`; if one of them was interrupted, the launcher shows the recovery result and **Retry cleanup** removes that copy. A DLL that the player installed is never removed. The `.kaleidoscope.lock` files in `rulesets` are leftover mutexes and do not mean the game is running.

## Building

Debug GUI package on a Windows machine with Rust (MSVC), .NET 10 SDK and Node.js 22 or newer:

```powershell
.\tools\kaleidoscope\scripts\package-launcher.ps1 -BuildProfile Debug
```

The script embeds the production web UI, assembles the bridge and verifies directory and ZIP hashes. It does not start the game.

Pushing a tag such as `v0.2.0` to the Kaleidoscope repository runs `release.yml`: it builds the Windows x64 portable ZIP and the Linux x64 tarball on GitHub-hosted runners and publishes them with `SHA256SUMS.txt` (unsigned). The Transfiguration bridge is not compiled there; pin a published Transfiguration release (version and archive SHA-256) in `bridge-release.json` first. The default server URL is `https://shdcloud.top`; change it in Settings.

Signed, reviewed releases run through manual CI producers on a dedicated Windows runner (`[self-hosted, Windows, X64, illyaverse-native]`): `build-kaleidoscope.yml` in this repository for the launcher and `build-production.yml` in Transfiguration for the bridge. Both read-only workflows require reviewers on their protected environments, check that the checkout matches the dispatched commit, and upload build inputs with provenance. Publishing is a separate step. The runner needs Git, Node.js 24, the .NET 10 SDK, MSVC with the Windows SDK, and a `x86_64-pc-windows-msvc` Rust toolchain.
