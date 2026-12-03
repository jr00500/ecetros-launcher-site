# Ecetros Launcher — 官方網站

**Ecetros Launcher** 是 Minecraft Java 版 RPG 伺服器 **Lvl Gate RPG** 的官方 Windows 啟動器。這個倉庫是啟動器的說明網站，透過 GitHub Pages 發佈。

Official website for **Ecetros Launcher**, the Windows launcher for the **Lvl Gate RPG** Minecraft: Java Edition server.

🌐 https://jr00500.github.io/ecetros-launcher-site/

> [!NOTE]
> **開發狀態：開發中（尚未公開發佈）**
> Ecetros Launcher 目前仍在開發中，尚未提供下載。這個網站用來說明啟動器的用途、帳號處理方式與隱私權政策，供 Microsoft Azure 應用程式註冊與 Minecraft AppID 審核參考。
>
> **Development status: in development, not yet released.**
> Ecetros Launcher is under active development and is not yet available for download. This site describes what the launcher does, how it handles player accounts, and its privacy policy, for the Microsoft Azure app registration and Minecraft AppID review. The launcher will be distributed only after the review is approved.

## 頁面 Pages

| 頁面 | 網址 |
| --- | --- |
| 首頁 Home | https://jr00500.github.io/ecetros-launcher-site/ |
| 隱私權聲明 Privacy Policy | https://jr00500.github.io/ecetros-launcher-site/privacy.html |
| 服務條款 Terms of Service | https://jr00500.github.io/ecetros-launcher-site/terms.html |

## 啟動器重點 Highlights

- 只支援微軟正版帳號登入，不支援離線帳號 — Microsoft account sign-in only; no offline accounts.
- 登入 token 只存在玩家電腦的 Windows 憑證管理員，不會傳送到我們的伺服器 — Tokens stay in Windows Credential Manager and are never sent to our servers.
- 原版遊戲檔案一律從 Mojang 官方伺服器下載 — Vanilla game files are downloaded from Mojang's official servers.
- 系統需求：Windows 10 / 11 x64

## 網站結構 Structure

```
index.html     首頁
privacy.html   隱私權聲明（中英對照）
terms.html     服務條款（中英對照）
404.html       找不到頁面
style.css      樣式
```

純靜態 HTML + CSS，沒有建置步驟、沒有追蹤碼、沒有第三方資源。修改後推上 `main` 分支，GitHub Pages 會在一兩分鐘內自動更新。

Plain static HTML + CSS — no build step, no trackers, no third-party resources. Pushing to `main` redeploys the site automatically.

---

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.
