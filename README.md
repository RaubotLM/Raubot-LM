# Raubot LM

[English](#english) ｜ [繁體中文](#繁體中文) ｜ [Website raubotlm.com](https://raubotlm.com)

## English

Raubot LM runs AI models on your own computers: chat, images, video, speech and transcription, on one machine or several. By default your data stays on your computers.

This repository is where releases are published and where community questions are asked.

![Drawing from inside a chat](https://raubotlm.com/assets/en/chat-draw.webp)

- **One program:** chat, images, video, speech and transcription.
- **Your own computers:** one machine, or several as a cluster.
- **Accounts for others:** two-step verification, passkeys and personal API tokens.
- **Records:** encrypted audit records, including inputs and outputs.

### Getting started

Installers are not available for download yet. Once they are:

1. Download the installer for your system from this repository and install it.
2. Create the administrator account:
   - Windows and macOS: the app asks you to when you open it.
   - Linux `.run`: the installer already created it. Read the sign-in details with `sudo /opt/raubot-lm/rlm-cli.sh user first-run` (shown only once, so save them), then open `http://127.0.0.1:3456/` in a browser on that computer.
   - Compute-only node: no account; pair it and work from the controller (see [Cluster](https://raubotlm.com/wiki/cluster/)).
3. Install a model from Models → Download.
4. Go to Chat, pick the model and start.

### What your computer needs

- Windows 10 or 11 (64-bit), macOS (Apple Silicon) or Linux (x86_64: Ubuntu 24.04 or 26.04, Debian 13, Rocky Linux 10; older versions are not supported).
- Graphics (Windows, Linux): a card with Vulkan (AMD, NVIDIA or Intel) and 8 GB of video memory or more.
- Graphics (macOS): the Apple Silicon graphics (Metal); video memory is the main memory, 8 GB or more.

### Plans

| | Free | Team | Enterprise |
|---|---|---|---|
| GPUs that run models | up to 2 | 3–5 | 6 or more |
| Accounts, two-step verification, passkeys, personal API tokens | ✓ | ✓ | ✓ |
| Remote use (built-in HTTPS or reverse proxy) | ✓ | ✓ | ✓ |
| Flow review (draft, submit, publish) | ✓ | ✓ | ✓ |
| Encrypted audit records, including inputs and outputs | ✓ | ✓ | ✓ |
| Cluster, and sending engines to workers | ✓ | ✓ | ✓ |
| Roles: Flow designer, Flow manager, Model manager | ✓ | ✓ | ✓ |
| Roles: Operator, Account manager, Auditor | – | ✓ | ✓ |
| Voice cloning (off by default; each user must accept a statement) | – | ✓ | ✓ |
| Shared model storage (SMB / NFS) | – | ✓ | ✓ |
| Individual permissions for each account | – | – | ✓ |
| Model groups, node load dashboard | – | – | ✓ |
| AD / LDAP sign-in and role groups | – | – | ✓ |
| Fully offline license activation | – | – | ✓ |

Only GPUs that run models are counted: each dedicated graphics card is 1, a computer without one is 1, and anything running no models is not counted.

The Free and Team editions renew a signed license pass over the internet from time to time; only an Enterprise offline license runs fully offline.

During the beta, the Free edition can use the web interface. From the official release on, Free does not include it.

Administrators can do everything. An account without a role can chat, generate and run published flows. API access uses personal API tokens only, each tied to an account; administrators can revoke any user's token. AD / LDAP settings and program updates stay with administrators.

What each role may do is listed in [Editions and roles](https://raubotlm.com/wiki/editions-and-roles/).

### Where to ask, and response times

Questions and problems about the program **and** the engines all go to [the issues of this repository](https://github.com/RaubotLM/Raubot-LM/issues/new/choose).

| Plan | Where to ask | First response |
|---|---|---|
| Free | [GitHub Issues](https://github.com/RaubotLM/Raubot-LM/issues/new/choose) (community) | Not guaranteed |
| Team | Ticket on the support site | Within 3 business days |
| Enterprise | Ticket on the support site | Next business day (5×8×NBD) |

Trials get the same as the plan being tried.

- Business hours are Monday to Friday, 09:00–18:00 Taiwan time (UTC+8), excluding Taiwanese public holidays and official work-suspension days such as typhoons.
- Requests received after 18:00 (UTC+8), or on a non-business day, count as received on the next business day.
- "Next business day" means a first reply before the end of the business day after we receive your request.
- These are times for a first reply, not for a fix. Only the latest version is supported.
- Planned leave is announced 14 days ahead, and response times move accordingly.
- There is no phone support, and no compensation for a missed response time.
- Questions about the program, engines and models all go to the same place. The support site opens together with paid licences.

If this page differs from the Traditional Chinese section, the Traditional Chinese section prevails.

### License

Raubot LM is proprietary software under a tiered license; see [LICENSE](LICENSE) (Traditional Chinese, the governing text) or [LICENSE.en](LICENSE.en) (English). Each Team or Enterprise license is for a single organization.

## 繁體中文

Raubot LM 讓你在自己的電腦上跑 AI 模型：聊天、繪圖、影片、語音和聽寫，一台或多台都可以。資料預設不會離開你的電腦。

這個 repo 用來發布程式和回答社群問題。

![聊天中直接畫圖](https://raubotlm.com/assets/zh-TW/chat-draw.webp)

- **一個程式：** 聊天、繪圖、影片、語音和聽寫。
- **用自己的電腦：** 一台就能跑，多台可以組成叢集。
- **可以開帳號給別人：** 二步驟驗證、passkey、個人 API token。
- **有紀錄：** 加密的稽核紀錄，含輸入和產出內容。

### 上手步驟

安裝檔尚未開放下載。開放之後：

1. 從這個 repo 下載你系統的安裝檔並安裝。
2. 建立管理者帳號：
   - Windows、macOS：開啟程式就會請你建立。
   - Linux `.run`：安裝時已自動建立。用 `sudo /opt/raubot-lm/rlm-cli.sh user first-run` 讀取登入資料（只能看一次，請馬上存好），再在那台電腦用瀏覽器開 `http://127.0.0.1:3456/`。
   - 純運算節點：不建帳號，配對後從主控操作（見[叢集](https://raubotlm.com/zh-tw/wiki/cluster/)）。
3. 到「模型 → 下載模型」安裝一個模型。
4. 到「聊天」選模型，開始對話。

### 需要什麼電腦

- Windows 10 或 11（64 位元）、macOS（Apple Silicon）或 Linux（x86_64；支援 Ubuntu 24.04／26.04、Debian 13、Rocky Linux 10，更舊的版本不支援）。
- 顯示卡（Windows、Linux）：支援 Vulkan 的顯示卡（AMD、NVIDIA、Intel），顯示記憶體 8 GB 起。
- 顯示卡（macOS）：用 Apple Silicon 內建的顯示晶片（Metal）；顯示記憶體就是主記憶體，8 GB 起。

### 版本

| | Free | Team | Enterprise |
|---|---|---|---|
| 跑模型的 GPU 數 | 2 個以內 | 3–5 個 | 6 個以上 |
| 帳號、二步驟驗證、passkey、個人 API token | ✓ | ✓ | ✓ |
| 遠端使用（內建 HTTPS 或反向代理） | ✓ | ✓ | ✓ |
| 流程審核（草稿、送審、發布） | ✓ | ✓ | ✓ |
| 加密的稽核紀錄（含輸入和產出內容） | ✓ | ✓ | ✓ |
| 叢集與派送引擎到運算節點 | ✓ | ✓ | ✓ |
| 角色：流程設計者、流程管理者、模型管理員 | ✓ | ✓ | ✓ |
| 角色：維運、帳號管理員、稽核 | – | ✓ | ✓ |
| 語音複製（預設關閉，每位使用者需自行同意聲明） | – | ✓ | ✓ |
| 共用模型儲存（SMB／NFS） | – | ✓ | ✓ |
| 每個帳號逐項勾選權限 | – | – | ✓ |
| 模型群組、節點負載儀表板 | – | – | ✓ |
| AD／LDAP 登入與角色群組 | – | – | ✓ |
| 完全離線啟用授權 | – | – | ✓ |

只數實際跑模型的 GPU：每張獨立顯示卡算 1 個，沒有獨顯的電腦整台算 1 個，不跑模型的不算。

免費版與 Team 版需要定期連網換發簽章授權通行證；只有 Enterprise 離線授權可以完全離線。

Beta 期間 Free 版可用網頁介面；正式版起 Free 不含網頁介面。

管理者什麼都能做。沒有任何角色的帳號可以聊天、生成內容、執行已發布的流程。API 一律使用個人 API token，每把綁定一個帳號，管理者可撤銷任何使用者的 token。AD／LDAP 設定和程式更新只有管理者能動。

每個角色能做什麼，見[版本與角色](https://raubotlm.com/zh-tw/wiki/editions-and-roles/)。

### 在哪裡問、多久回覆

程式**和引擎**的問題都請到[這裡的 Issues](https://github.com/RaubotLM/Raubot-LM/issues/new/choose) 發問。

| 方案 | 在哪裡問 | 首次回覆時間 |
|---|---|---|
| Free | [GitHub Issues](https://github.com/RaubotLM/Raubot-LM/issues/new/choose)（社群支援） | 不保證 |
| Team | 支援網站開工單 | 3 個工作日內 |
| Enterprise | 支援網站開工單 | 下一個工作日內（5×8×NBD） |

試用期間比照所試用的方案。

- 工作時間是週一到週五 09:00–18:00（台灣時間，UTC+8），台灣的國定假日和停班日（例如颱風假）除外。
- 每天 18:00（UTC+8）後收到的案件，以及非工作日收到的案件，算下一個工作日收到。
- 「下一個工作日內」是指在收到後的下一個工作日結束前回覆第一次。
- 以上是第一次回覆的時間，不是問題修好的時間。只支援最新版本。
- 預定的休假會在 14 天前公告，回覆時間順延。
- 沒有電話支援；沒有趕上回覆時間不提供賠償。
- 程式、引擎、模型的問題都在同一個地方問。支援網站會和付費授權一起開放。

### 授權

Raubot LM 是分級專有授權軟體，條款見 [LICENSE](LICENSE)。每份 Team 或 Enterprise 授權限單一組織使用。
