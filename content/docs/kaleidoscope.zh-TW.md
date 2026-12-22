---
title: Kaleidoscope 啟動器
description: 啟動器做什麼、如何處理 lazer 資料，以及如何建置。
---

Kaleidoscope 是 Windows 的圖形啟動器。它讓 stable 或 lazer 連到你的伺服器、並顯示狀態。不想用啟動器的玩家可以[直接安裝 DLL](./connecting-players.md)。

## 伺服器網址

玩家填入 HTTPS 基底網址，例如 `https://your-illyaverse.example`：完整的 ASCII DNS 名稱，不含登入資訊、路徑、查詢參數或 fragment。IP、單段主機名稱、尾端句點與 `ppy.sh` 名稱都會被拒絕。lazer 可以使用自訂 HTTPS 連接埠；stable 固定 443，所以其他連接埠時啟動器會停用 stable。

網址在啟動時固定，之後修改只影響下一次啟動。任何 lazer 版本都能啟動，未測試的版本會標示出來。橋接缺少、無法保護遊戲或連線失敗時，啟動器會停止，絕不會切回官方伺服器。

## lazer 資料

- 啟動器沿用已安裝遊戲的圖譜庫（`client.realm`、`files`）與遊戲設定（`game.ini`）。它會辨識一般、portable 與 `storage.ini` 位置；無法安全確認時會停止，而不是建立空白圖譜庫。
- 只有七項登入資料另外保存，位於同一資料夾的 `auth.illyaverse.json`，並依伺服器來源區分：`Username`、`Token`、`SaveUsername`、`SavePassword`、`WasSupporter`、`UserOnlineStatus`、`PMFriendsOnly`。切換伺服器絕不會沿用另一個伺服器的 token。
- 同一個 lazer 資料夾同時只支援一個遊戲。啟動器會先關閉所選安裝，並拒絕其他偵測到的 lazer 程序。

## Linux

啟動器也能在 Linux x64 上執行，僅支援 lazer。它用遊戲自己的 `libhostfxr.so` 載入已安裝的遊戲、透過 `/proc` 追蹤程序，資料放在 `$XDG_DATA_HOME`（`~/.local/share`）。請選擇 lazer 的 `osu.AppImage`（先用 `chmod +x` 設為可執行）；它會被解壓縮一次到啟動器的私有資料夾，也可以直接選擇已解壓縮的安裝。不支援 osu!stable。圖形介面需要 GTK 3 與 WebKitGTK 4.1。

這個版本仍是實驗性質。載入程式（hostfxr 與 startup hook）與程序處理在 Linux 上有測試涵蓋，但尚未用真實的遊戲跑過。

## 清理

橋接從啟動器自己的資料夾載入，遊戲關閉後不會留下任何檔案。舊版啟動器會把 DLL 複製到 `rulesets`；如果當時異常中斷，啟動器會顯示復原結果，「重試清理」會移除那份檔案。玩家自己安裝的 DLL 絕不會被刪除。`rulesets` 裡的 `.kaleidoscope.lock` 是遺留的互斥鎖，不代表遊戲正在執行。

## 建置

在已安裝 Rust（MSVC）、.NET 10 SDK 與 Node.js 22 以上的 Windows 上建置 Debug GUI 套件：

```powershell
.\tools\kaleidoscope\scripts\package-launcher.ps1 -BuildProfile Debug
```

腳本會內嵌正式版網頁介面、組裝橋接，並驗證目錄與 ZIP 雜湊。它不會啟動遊戲。

推送 `v0.2.0` 這類 tag 到 Kaleidoscope repository 會執行 `release.yml`：在 GitHub 託管的 runner 上建置 Windows x64 的免安裝 ZIP 與 Linux x64 的 tarball，並連同 `SHA256SUMS.txt` 發布（未簽署）。Transfiguration 橋接不在那裡編譯；請先在 `bridge-release.json` 固定一個已發布的 Transfiguration release（版本與壓縮檔 SHA-256）。預設伺服器網址是 `https://shdcloud.top`，可在設定中更改。

有簽署、經審閱的 Release 則透過專用 Windows runner（`[self-hosted, Windows, X64, illyaverse-native]`）上的手動 CI 產出：啟動器用本 repository 的 `build-kaleidoscope.yml`，橋接用 Transfiguration 的 `build-production.yml`。兩個 workflow 都是唯讀，需要受保護環境的審核者，會檢查 checkout 與派送的 commit 一致，並上傳含來源證明的建置輸入。發布是另一個步驟。runner 需要 Git、Node.js 24、.NET 10 SDK、含 Windows SDK 的 MSVC，以及 `x86_64-pc-windows-msvc` 的 Rust 工具鏈。
