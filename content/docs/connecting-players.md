---
title: Connecting players
description: What players do to connect, and what you must provide.
---

Players follow the **Connect** page on your site. This page explains what sits behind it.

## What you provide

- A public domain with working DNS and trusted HTTPS ([Deployment](./deployment.md)). Players never edit their hosts file on a public server.
- A download link for the launcher: set `KALEIDOSCOPE_DOWNLOAD_URL` to an HTTPS URL and recreate Serendipity. Until it is set, the Connect page tells players the link is not public yet.
- Working SMTP if you want email verification and password reset ([Configuration](./configuration.md)).

## How each client connects

| Client     | Method                                                                                                                                                                          |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| osu!stable | A shortcut with `-devserver <your-domain>` (root domain only, no scheme, path or port; always port 443), or the Kaleidoscope launcher                                           |
| osu!lazer  | Kaleidoscope launches the official install with the Transfiguration bridge, or the player installs the bridge DLL directly (below). The beatmap library and game settings are reused; only sign-in data is stored separately per server |

All methods reject official `ppy.sh` addresses. A launcher session that cannot connect never falls back to the official servers.

## Installing the DLL without the launcher

1. Take `osu.Game.Rulesets.Transfiguration.dll` from the launcher package.
2. In osu!lazer, open Settings, open the osu! folder, then close the game.
3. Put the DLL in the `rulesets` folder there. Create the folder if needed.
4. Start osu!lazer, search the settings for **Illyaverse** and enter your server address.
5. Restart osu!lazer and sign in with the account of your server.

The address can also be written by hand: `Server = https://your-illyaverse.example` in `illyaverse.ini`, next to `game.ini`.

This DLL is active every time osu!lazer starts. Without an address, with an invalid address, or in an osu! release that the DLL cannot protect, the game starts as an ordinary official session, and the same settings page says which server is in use. Official and private sign-in data are kept apart in both directions. To go back, clear the address or delete the DLL.

## Supported lazer versions

The bridge checks the parts of the game it needs, not the version number, so an ordinary lazer update does not need a new package. If an update removes something required, the launcher stops with a reason and a directly installed DLL plays on the official servers; ship a new DLL then. If only a convenience is affected, such as audio previews, that one feature is switched off.

The same DLL is tested with `2026.1005.1`, `2026.1215.0` and `2026.1222.0`. It must be compiled against the oldest of them. See [Status](./status.md) for what those tests cover.

## Testing on one Windows PC

A local test server uses `illya.test`, which needs no purchased domain.

```powershell
.\infra\setup-client-test.ps1
docker compose --env-file .env.client-test.local -p illyaverse-client-test -f compose.yaml -f compose.client-test.yaml up -d --build --wait
```

This creates `.env.client-test.local`, uses its own volumes and network, and publishes only `127.0.0.1:80` and `443`. Caddy signs a local certificate for the root domain and the game hosts (`osu`, `c`, `ce`, `c4`, `api`, `spectator`, `bss`, `a`, `b`). You must:

1. Map those hostnames to `127.0.0.1` in your hosts file.
2. Export Caddy's public root certificate (`/data/caddy/pki/authorities/local/root.crt`) and trust it. Never export `root.key` or the whole Caddy volume.

`infra/connect-client-test.ps1` automates the check and the trust step. Kaleidoscope never edits hosts or installs certificates, and never skips TLS verification.

## Before opening registration

Test the exact stable and lazer versions you support: sign-in, chat, download, play, score submission and replay, multiplayer and reconnect. See [Status](./status.md) for what has already been verified.
