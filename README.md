# Ecetros Launcher

### 💬 [加入 Discord 社群 Join our Discord → discord.gg/bCQ2m9tndP](https://discord.gg/bCQ2m9tndP)
### 🌐 [官方網站 Website → jr00500.github.io/ecetros-launcher-site](https://jr00500.github.io/ecetros-launcher-site/)

**Ecetros Launcher** 是 Minecraft Java 版 RPG 伺服器 **Lvl Gate RPG** 的官方 Windows 啟動器。

**Ecetros Launcher** is the official Windows launcher for **Lvl Gate RPG**, a Minecraft: Java Edition RPG server.

> [!NOTE]
> **開發狀態：開發中（尚未公開發佈）**
> Ecetros Launcher 目前仍在開發中，尚未提供下載。本頁說明啟動器的用途、帳號處理方式、隱私權政策與服務條款，供 Microsoft Azure 應用程式註冊與 Minecraft AppID 審核參考。審核通過後才會發佈。
>
> **Development status: in development, not yet released.**
> Ecetros Launcher is under active development and is not yet available for download. This page describes what the launcher does, how it handles player accounts, its privacy policy and terms of service, for the Microsoft Azure app registration and Minecraft AppID review. The launcher will be released only after the review is approved.

## 目錄 Contents

- [啟動器做什麼 What the launcher does](#啟動器做什麼-what-the-launcher-does)
- [帳號與安全 Accounts & security](#帳號與安全-accounts--security)
- [登入流程 How sign-in works](#登入流程-how-sign-in-works)
- [遊戲檔案與更新 Game files & updates](#遊戲檔案與更新-game-files--updates)
- [系統需求 System requirements](#系統需求-system-requirements)
- [常見問題 FAQ](#常見問題-faq)
- [隱私權聲明 Privacy Policy](#隱私權聲明-privacy-policy)
- [服務條款 Terms of Service](#服務條款-terms-of-service)
- [聯絡 Contact](#聯絡-contact)

---

## 啟動器做什麼 What the launcher does

- 使用玩家的**微軟帳號**登入正版 Minecraft。
- 原版遊戲檔案一律從 **Mojang 官方伺服器**下載，我們不自行散布遊戲檔案。
- 自動安裝 Fabric、伺服器專用的客戶端模組、Sodium、Iris 與伺服器資源包。
- 檢查檔案是否完整、是否有更新，然後啟動遊戲並連到 Lvl Gate RPG。

The launcher signs players in with their Microsoft account, downloads the vanilla game files directly from Mojang's official servers (we never redistribute them), installs Fabric, our server's client-side mods, Sodium, Iris and our resource pack, then starts the game and connects to Lvl Gate RPG.

## 帳號與安全 Accounts & security

- **只支援微軟正版帳號登入**（Microsoft 官方裝置碼登入流程）。
- **不支援離線帳號**，也不支援任何非官方的登入方式。
- 密碼只在微軟自己的登入頁面輸入，啟動器看不到、也不保存密碼。
- 登入 token 只保存在**玩家自己電腦的 Windows 憑證管理員**，**不會傳送到我們的伺服器**。
- 遊戲伺服器使用 Mojang 標準的連線驗證流程確認玩家身分，我們的伺服器碰不到玩家的帳號憑證。
- 啟動器與遊戲日誌會遮蔽所有 token。

**Microsoft account sign-in only. Offline / cracked accounts are not supported.** Sign-in uses Microsoft's official device code flow, so the password is only ever entered on Microsoft's own page. Sign-in tokens are stored only on the player's own PC, in Windows Credential Manager, and are **never sent to our servers**. Our game server verifies players with Mojang's standard session server (`join` / `hasJoined`), so it never sees account credentials. All tokens are redacted from launcher and game logs.

## 登入流程 How sign-in works

啟動器使用 Microsoft 官方的 **OAuth 2.0 裝置碼流程**（device code flow），只申請兩個權限：

The launcher uses Microsoft's official **OAuth 2.0 device code flow** and requests only two scopes:

| 權限 Scope | 用途 Purpose |
| --- | --- |
| `XboxLive.signin` | 用微軟帳號登入 Xbox Live，取得 Minecraft 遊戲身分<br>Sign in to Xbox Live to obtain the Minecraft identity |
| `offline_access` | 取得 refresh token，玩家不必每次重新登入<br>Get a refresh token so players don't have to sign in every time |

1. 啟動器顯示一組代碼，玩家在**微軟官方網頁**輸入代碼並登入。
   The launcher shows a code; the player enters it and signs in on **Microsoft's own web page**.
2. 用 Microsoft token 換取 Xbox Live token，再換取 XSTS token。
   The Microsoft token is exchanged for an Xbox Live token, then an XSTS token.
3. 用 XSTS token 向 Minecraft 服務（`login_with_xbox`）取得 Minecraft token。
   The XSTS token is used to obtain a Minecraft token (`login_with_xbox`).
4. 查詢 `/minecraft/profile`，確認帳號擁有 Java 版，並取得玩家名稱與 UUID。
   `/minecraft/profile` is queried to confirm Java Edition ownership and get the username and UUID.
5. 之後用 refresh token 自動續期。所有 token 都只存在 Windows 憑證管理員。
   Tokens are refreshed automatically and stored only in Windows Credential Manager.

進入伺服器時，遊戲用 Mojang 標準的 `join` / `hasJoined` 流程驗證身分：玩家的遊戲向 Mojang 宣告加入，我們的伺服器再向 Mojang 確認。**我們的伺服器不會收到玩家的任何 token。**

When joining the server, identity is verified with Mojang's standard `join` / `hasJoined` session flow: the game client announces the join to Mojang, and our server confirms it with Mojang. **Our server never receives any of the player's tokens.**

## 遊戲檔案與更新 Game files & updates

- 原版遊戲、函式庫、素材與 **Java 執行環境**都從 Mojang 官方下載，玩家不需要自己安裝 Java。
- 遊戲裝在啟動器自己的資料夾（`%APPDATA%\Ecetros Launcher`），**不會動到玩家原本的 `.minecraft`**。
- 伺服器需要的檔案列在一份**經數位簽章的清單**中，每個檔案都用 SHA-256 驗證，簽章或雜湊不符就不會啟動。
- 每次開啟只下載有變動的檔案；存檔、截圖、光影包與遊戲設定不會被刪除。

Vanilla game files, libraries, assets and the **Java runtime** are all downloaded from Mojang's official servers. The game is installed in the launcher's own folder and **never touches the player's existing `.minecraft`**. Server files are listed in a **digitally signed manifest** and every file is checked with SHA-256; the game will not start if a signature or hash does not match. Saves, screenshots, shader packs and settings are never deleted.

## 系統需求 System requirements

| 項目 Item | 需求 Requirement |
| --- | --- |
| 作業系統 OS | Windows 10 / 11（64 位元 x64） |
| 帳號 Account | 已購買 Minecraft: Java Edition 的微軟帳號<br>A Microsoft account that owns Minecraft: Java Edition |
| 網路 Network | 首次安裝需要下載遊戲與模組檔案<br>First install downloads the game and mod files |

## 常見問題 FAQ

<details>
<summary><b>為什麼不支援離線帳號？ Why are offline accounts not supported?</b></summary>

Lvl Gate RPG 只開放擁有正版 Minecraft Java 版的玩家，這也是 Minecraft EULA 的要求。正版驗證能確保每個角色都屬於真正的帳號擁有者，避免冒用。

Lvl Gate RPG is only for players who own Minecraft: Java Edition, as the Minecraft EULA requires. Genuine-account verification makes sure every character belongs to its real owner.
</details>

<details>
<summary><b>啟動器會知道我的微軟密碼嗎？ Does the launcher see my password?</b></summary>

不會。玩家是在微軟官方網頁輸入密碼，啟動器只會收到微軟發給它的 token。

No. The password is typed on Microsoft's own page; the launcher only receives the tokens Microsoft issues.
</details>

<details>
<summary><b>如何登出或換帳號？ How do I sign out or switch accounts?</b></summary>

在啟動器裡按「登出」，存在 Windows 憑證管理員的 token 就會被清除。也可以到 Microsoft 帳戶的「隱私權 → 應用程式和服務」撤銷 Ecetros Launcher 的存取權。

Click "Sign out" in the launcher to clear the tokens from Windows Credential Manager. Access can also be revoked from the Microsoft account's apps and services page.
</details>

<details>
<summary><b>如何完全移除啟動器？ How do I remove the launcher completely?</b></summary>

先在啟動器裡登出，再從 Windows「設定 → 應用程式」解除安裝。如果也要刪除遊戲檔案，可以手動刪除 `%APPDATA%\Ecetros Launcher` 資料夾。

Sign out in the launcher, uninstall it from Windows Settings → Apps, and delete the `%APPDATA%\Ecetros Launcher` folder to also remove the game files.
</details>

<details>
<summary><b>可以自己加模組或光影嗎？ Can I add my own mods or shaders?</b></summary>

模組由伺服器統一管理，不能自行加入。光影包可以自己放進 `shaderpacks` 資料夾使用。

Mods are managed by the server and cannot be added. Players can put their own shader packs in the `shaderpacks` folder.
</details>

---

## 隱私權聲明 Privacy Policy

最後更新 Last updated：2026-12-03 ・ 網頁版 Web version：[privacy.html](https://jr00500.github.io/ecetros-launcher-site/privacy.html)

### 1. 我們收集的資料 Data we collect

- **Minecraft 玩家名稱**與 **UUID**：玩家連進 Lvl Gate RPG 時，遊戲伺服器會記錄這兩項資料，用來辨識玩家在伺服器內的角色、進度與物品。
- 伺服器內的遊戲資料：例如角色等級、任務進度、聊天紀錄，與一般 Minecraft 伺服器相同。

When a player joins Lvl Gate RPG, the game server stores the **Minecraft username and UUID** to identify the in-game character, progress and items, together with normal in-game data (such as character level, quest progress and chat), as any Minecraft server does.

### 2. 我們不收集的資料 Data we do NOT collect

- **不收集、不保存**微軟帳號密碼。登入在微軟自己的頁面完成，啟動器看不到密碼。
- 登入後取得的 token（Microsoft、Xbox Live、Minecraft）**只保存在玩家電腦上，不會傳送到我們的伺服器**。
- 啟動器與網站沒有任何追蹤碼、廣告或分析工具。

We **never collect or store Microsoft account passwords**. Access tokens (Microsoft, Xbox Live and Minecraft) **stay on the player's computer and are never sent to our servers**. The launcher and website contain no trackers, ads or analytics.

### 3. 保存在玩家電腦上的資料 Data stored on the player's computer

- 登入 token 只保存在 **Windows 憑證管理員**（Windows Credential Manager），不會寫成一般檔案。
- 啟動器設定、遊戲檔案、Java 執行環境與下載快取保存在 `%APPDATA%\Ecetros Launcher`。
- 啟動器用一個本機 SQLite 資料庫記錄設定與檔案更新狀態，**裡面不存放任何 token**。
- 在啟動器中登出會清除憑證管理員裡的 token；解除安裝後可手動刪除上述資料夾，移除其餘資料。

Sign-in tokens are kept only in Windows Credential Manager, never in plain files. Settings, game files, the Java runtime and download cache are kept in `%APPDATA%\Ecetros Launcher`. A local SQLite database stores settings and update state and **contains no tokens**. Signing out clears the tokens; after uninstalling, the folder above can be deleted to remove the rest.

### 4. 第三方服務 Third-party services

登入與下載時，啟動器**直接**和下列官方服務溝通，不經過我們的伺服器：Microsoft（帳號登入）、Xbox Live（遊戲身分驗證）、Mojang / Minecraft 服務（確認遊戲擁有權、下載原版遊戲檔案、多人連線驗證）。這些服務如何處理資料，請參考各自的隱私權聲明，例如 [Microsoft 隱私權聲明](https://privacy.microsoft.com/privacystatement)。模組與資源包可能從其官方發佈來源（例如 Modrinth）或我們的檔案伺服器下載，下載時不會附帶帳號資訊。

During sign-in and downloads the launcher talks **directly** to Microsoft, Xbox Live and Mojang / Minecraft services — not through our servers. Their handling of data is covered by their own privacy policies, such as the [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement). Mods and resource packs may be downloaded from their official sources (such as Modrinth) or from our file server; no account information is sent with these downloads.

### 5. 日誌 Logs

啟動器與遊戲的日誌只存在玩家電腦上，並會**遮蔽所有 token**。玩家主動提供日誌協助除錯時，裡面不會包含登入憑證。

Launcher and game logs stay on the player's computer and **all tokens are redacted**, so logs shared for troubleshooting never contain sign-in credentials.

### 6. 資料刪除與聯絡 Data deletion & contact

如果想查詢或要求刪除在 Lvl Gate RPG 伺服器內的資料（玩家名稱、UUID 與遊戲進度），或對本聲明有任何問題，請透過下方[聯絡方式](#聯絡-contact)聯絡我們。我們會在確認申請人是該帳號的擁有者後處理請求。

To request access to or deletion of data on the Lvl Gate RPG server (username, UUID and game progress), or for any questions about this policy, use the [contact](#聯絡-contact) below. We will process the request after verifying account ownership.

### 7. 聲明變更 Changes

本聲明如有更新，會修改「最後更新」日期。If this policy changes, the "Last updated" date will be updated.

---

## 服務條款 Terms of Service

最後更新 Last updated：2026-12-03 ・ 網頁版 Web version：[terms.html](https://jr00500.github.io/ecetros-launcher-site/terms.html)

使用 Ecetros Launcher 與 Lvl Gate RPG 伺服器，即表示同意以下條款。By using Ecetros Launcher and the Lvl Gate RPG server, you agree to these terms.

1. **正版帳號 Genuine account**：必須持有已購買 Minecraft: Java Edition 的微軟帳號，不支援離線帳號。You must own Minecraft: Java Edition on your Microsoft account; offline accounts are not supported.
2. **禁止修改與作弊 No tampering or cheating**：禁止修改、反編譯或重新包裝啟動器，禁止使用作弊客戶端、外掛或未經允許的模組，違反者可能被停權。Do not modify, decompile or repackage the launcher, or use cheat clients, hacks or unapproved mods. Violations may result in a ban.
3. **伺服器規則 Server rules**：遊戲內行為規範另見 [Discord 社群](https://discord.gg/bCQ2m9tndP) 公告，規則可能隨時更新。In-game rules are published in our [Discord community](https://discord.gg/bCQ2m9tndP) announcements and may be updated at any time.
4. **Minecraft EULA 與使用指南**：必須同時遵守 [Minecraft EULA](https://www.minecraft.net/eula) 與 [Minecraft 使用指南 Usage Guidelines](https://aka.ms/mcusageguidelines)。You must also follow the Minecraft EULA and Usage Guidelines.
5. **免責 Disclaimer**：啟動器以「現況」提供。Lvl Gate RPG 是玩家社群經營的伺服器，與 Mojang、Microsoft 無關。The launcher is provided "as is". Lvl Gate RPG is a community-run server and is not affiliated with Mojang or Microsoft.

---

## 聯絡 Contact

問題、建議或資料刪除請求 Questions, feedback or data deletion requests：

- Discord：https://discord.gg/bCQ2m9tndP
- Email：jera00500@gmail.com

## 倉庫內容 Repository contents

```
index.html     網站首頁 Website home
privacy.html   隱私權聲明 Privacy Policy
terms.html     服務條款 Terms of Service
404.html       找不到頁面 Not found page
style.css      樣式 Styles
```

純靜態 HTML + CSS，沒有建置步驟、沒有追蹤碼、沒有第三方資源。Plain static HTML + CSS — no build step, no trackers, no third-party resources.

---

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.
