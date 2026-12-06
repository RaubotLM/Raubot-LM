# Raubot LM

[English](#english) ｜ [繁體中文](#繁體中文)

## English

Raubot LM runs AI models on your own computers: chat, images, video, speech and transcription, on one machine or several.

This repository is where releases are published and where community questions are asked. Questions and problems about the program **and** the engines all go to [the issues of this repository](https://github.com/RaubotLM/Raubot-LM/issues/new/choose).

### Features and roles by plan

| Feature | Free | Team | Enterprise |
|---|:---:|:---:|:---:|
| Accounts, two-step verification, passkeys, personal API tokens (tied to the account, revocable by administrators) | ✓ | ✓ | ✓ |
| Remote use (built-in HTTPS or reverse proxy) | ✓ | ✓ | ✓ |
| Flow review: draft, submit, publish | ✓ | ✓ | ✓ |
| Voice cloning (off by default; each user must accept a statement) | — | ✓ | ✓ |
| Roles: Flow designer, Flow manager, Model manager | ✓ | ✓ | ✓ |
| Encrypted audit records, including inputs and outputs | ✓ | ✓ | ✓ |
| Roles: Operator, Account manager, Auditor | — | ✓ | ✓ |
| Individual permissions for each account | — | — | ✓ |
| Cluster and sending engines to workers | ✓ | ✓ | ✓ |
| Shared model storage (SMB / NFS) | — | ✓ | ✓ |
| Model groups | — | — | ✓ |
| Node load dashboard | — | — | ✓ |
| AD / LDAP sign-in and role groups | — | — | ✓ |
| Fully offline license activation³ | — | — | ✓ |

³ The Free and Team editions renew a signed license pass over the internet from time to time; only an Enterprise offline license runs fully offline.

- **Flow designer**: builds flow drafts, tests them and submits them for review.
- **Flow manager**: also reviews, publishes and removes flows, and picks the flow chat uses.
- **Model manager**: downloads, removes and configures models, and manages engines.
- **Operator**: models, engines and the cluster.
- **Account manager**: creates and manages non-administrator accounts, within their own permissions.
- **Auditor**: reads the records, including recorded content.

Administrators can do everything. An account without a role can chat, generate and run published flows. API access uses personal API tokens only, each tied to an account; administrators can revoke any user's token. AD / LDAP settings and program updates stay with administrators.

### Support and response times

| Plan | Where to ask | First response |
|---|---|---|
| Free | [GitHub Issues](https://github.com/RaubotLM/Raubot-LM/issues/new/choose) (community) | Not guaranteed |
| Team | Ticket on the support site | Within 3 business days |
| Enterprise | Ticket on the support site | Next business day (5×8×NBD) |

Trials get the same as the plan being tried.

- Business hours are Monday to Friday, 09:00–18:00 Taiwan time (UTC+8), excluding Taiwanese public holidays and official work-suspension days such as typhoons.
- "Next business day" means a first reply before the end of the business day after we receive your request.
- These are times for a first reply, not for a fix. Only the latest version is supported.
- Planned leave is announced 14 days ahead, and response times move accordingly.
- There is no phone support, and no compensation for a missed response time.
- Questions about the program, engines and models all go to the same place. The support site opens together with paid licences.

If this page differs from the Traditional Chinese section, the Traditional Chinese section prevails.

## 繁體中文

Raubot LM 讓你在自己的電腦上跑 AI 模型：聊天、繪圖、影片、語音和聽寫，一台或多台都可以。

這個 repo 用來發布程式和回答社群問題。程式**和引擎**的問題都請到[這裡的 Issues](https://github.com/RaubotLM/Raubot-LM/issues/new/choose) 發問。

### 各版本功能與角色

| 功能 | Free | Team | Enterprise |
|---|:---:|:---:|:---:|
| 帳號、二步驟驗證、passkey、個人 API token（綁定帳號，管理者可撤銷） | ✓ | ✓ | ✓ |
| 遠端使用（內建 HTTPS 或反向代理） | ✓ | ✓ | ✓ |
| 流程審核：草稿、送審、發布 | ✓ | ✓ | ✓ |
| 語音複製（預設關閉，每位使用者需自行同意聲明） | — | ✓ | ✓ |
| 角色：流程設計者、流程管理者、模型管理員 | ✓ | ✓ | ✓ |
| 加密的稽核紀錄（含輸入和產出內容） | ✓ | ✓ | ✓ |
| 角色：維運、帳號管理員、稽核 | — | ✓ | ✓ |
| 每個帳號逐項勾選權限 | — | — | ✓ |
| 叢集與派送引擎到運算節點 | ✓ | ✓ | ✓ |
| 共用模型儲存（SMB／NFS） | — | ✓ | ✓ |
| 模型群組 | — | — | ✓ |
| 節點負載儀表板 | — | — | ✓ |
| AD／LDAP 登入與角色群組 | — | — | ✓ |
| 完全離線啟用授權³ | — | — | ✓ |

³ 免費版與 Team 版需要定期連網換發簽章授權通行證；只有 Enterprise 離線授權可以完全離線。

- **流程設計者**：做流程草稿、自己測試、送審。
- **流程管理者**：另可審核、發布、刪除流程，並指定聊天使用的流程。
- **模型管理員**：下載、刪除、設定模型，管理引擎。
- **維運**：管理模型、引擎和叢集。
- **帳號管理員**：建立和管理非管理者的帳號，範圍不超過自己的權限。
- **稽核**：查看紀錄，包括內容紀錄。

管理者什麼都能做。沒有任何角色的帳號可以聊天、生成內容、執行已發布的流程。API 一律使用個人 API token，每把綁定一個帳號，管理者可撤銷任何使用者的 token。AD／LDAP 設定和程式更新只有管理者能動。

### 支援與回覆時間

| 方案 | 在哪裡問 | 首次回覆時間 |
|---|---|---|
| Free | [GitHub Issues](https://github.com/RaubotLM/Raubot-LM/issues/new/choose)（社群支援） | 不保證 |
| Team | 支援網站開工單 | 3 個工作日內 |
| Enterprise | 支援網站開工單 | 下一個工作日內（5×8×NBD） |

試用期間比照所試用的方案。

- 工作時間是週一到週五 09:00–18:00（台灣時間，UTC+8），台灣的國定假日和停班日（例如颱風假）除外。
- 「下一個工作日內」是指在收到後的下一個工作日結束前回覆第一次。
- 以上是第一次回覆的時間，不是問題修好的時間。只支援最新版本。
- 預定的休假會在 14 天前公告，回覆時間順延。
- 沒有電話支援；沒有趕上回覆時間不提供賠償。
- 程式、引擎、模型的問題都在同一個地方問。支援網站會和付費授權一起開放。
