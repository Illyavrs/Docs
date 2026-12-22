---
title: 讓玩家連線
description: 玩家要做什麼才能連線，以及你必須提供什麼。
---

玩家依照你網站上的「連線教學」頁操作。這一頁說明背後的東西。

## 你要提供的

- 有正確 DNS 與受信任 HTTPS 的公開網域（見[部署](./deployment.md)）。公開伺服器上，玩家完全不需要修改 hosts。
- 啟動器的下載連結：把 `KALEIDOSCOPE_DOWNLOAD_URL` 設為 HTTPS 網址並重新建立 Serendipity。未設定前，連線教學頁會告訴玩家連結尚未公開。
- 若要信箱驗證與忘記密碼，需要可用的 SMTP（見[設定](./configuration.md)）。

## 各客戶端如何連線

| 客戶端     | 方式                                                                                                                |
| ---------- | ------------------------------------------------------------------------------------------------------------------- |
| osu!stable | 建立帶有 `-devserver <你的網域>` 的捷徑（只填根網域，不含協定、路徑或連接埠；固定 443），或使用 Kaleidoscope 啟動器 |
| osu!lazer  | Kaleidoscope 以 Transfiguration 橋接啟動官方安裝，或由玩家直接安裝橋接 DLL（見下方）。沿用圖譜庫與遊戲設定；只有登入資料會依伺服器分開保存              |

所有方式都拒絕官方 `ppy.sh` 位址。用啟動器開啟時，連線失敗也絕不會退回官方伺服器。

## 不用啟動器，直接安裝 DLL

1. 從啟動器套件取出 `osu.Game.Rulesets.Transfiguration.dll`。
2. 在 osu!lazer 的設定中開啟 osu! 資料夾，然後關閉遊戲。
3. 把 DLL 放進裡面的 `rulesets` 資料夾；沒有就自己建立。
4. 開啟 osu!lazer，在設定中搜尋 **Illyaverse**，填入伺服器位置。
5. 重新啟動 osu!lazer，使用該伺服器的帳號登入。

也可以手動填寫：在 `game.ini` 旁的 `illyaverse.ini` 寫入 `Server = https://your-illyaverse.example`。

放入後，每次開啟 osu!lazer 都會生效。沒有填位置、位置無效，或 DLL 無法保護目前的 osu! 版本時，遊戲會以一般的官方連線啟動，同一個設定頁會顯示目前使用哪個伺服器。官方與私服的登入資料互不外流。想恢復原狀，清空位置或刪除 DLL 即可。

## 支援的 lazer 版本

橋接檢查的是遊戲中它需要的部分，而不是版本號碼，所以一般的 lazer 更新不需要新套件。如果更新移除了必要的部分，啟動器會停止並顯示原因，直接安裝的 DLL 則改連官方伺服器；這時才需要提供新的 DLL。如果只影響試聽之類的附加功能，就只會關閉那一項。

同一個 DLL 已在 `2026.1005.1`、`2026.1215.0` 與 `2026.1222.0` 測試。編譯時必須以其中最舊的版本為準。測試範圍見[狀態](./status.md)。

## 在一台 Windows 電腦上測試

本機測試伺服器使用 `illya.test`，不需要購買網域。

```powershell
.\infra\setup-client-test.ps1
docker compose --env-file .env.client-test.local -p illyaverse-client-test -f compose.yaml -f compose.client-test.yaml up -d --build --wait
```

這會建立 `.env.client-test.local`，使用自己的 volume 與網路，只公開 `127.0.0.1:80` 與 `443`。Caddy 會為根網域與遊戲主機（`osu`、`c`、`ce`、`c4`、`api`、`spectator`、`bss`、`a`、`b`）簽發本機憑證。你必須：

1. 在 hosts 把這些主機名稱對應到 `127.0.0.1`。
2. 匯出並信任 Caddy 的公開根憑證（`/data/caddy/pki/authorities/local/root.crt`）。絕不要匯出 `root.key` 或整個 Caddy volume。

`infra/connect-client-test.ps1` 會自動化檢查與信任步驟。Kaleidoscope 絕不會修改 hosts 或安裝憑證，也絕不會略過 TLS 驗證。

## 開放註冊之前

實際測試你支援的 stable 與 lazer 確切版本：登入、聊天、下載、遊玩、成績提交與 replay、多人遊戲與重新連線。已驗證的內容見[狀態](./status.md)。
