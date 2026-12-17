# cga-mcp

**Let your AI coding assistant build and run your backend.**

[![npm](https://img.shields.io/npm/v/cga-mcp)](https://www.npmjs.com/package/cga-mcp)

cga-mcp connects Claude Code, Cursor, Codex, Gemini CLI, VS Code and Claude Desktop to [CodeGenApps (CGA)](https://codegenapps.com).
Describe your app in plain words — your AI designs the database, sets permissions, deploys a REST / GraphQL API and ships your website.
Every production change waits for your approval.

[繁體中文說明](#繁體中文)

![Demo: Claude Code builds a points membership API with cga-mcp](https://raw.githubusercontent.com/codegenapps/cga-mcp-releases/refs/heads/main/assets/demo.gif)

<sub>A real Claude Code session on cgapps.dev (deploy waits sped up): new project → tables and permissions → deploy → admin-only workflows → API tests, including permission checks.</sub>

## Quick start

```bash
npx -y cga-mcp setup
```

1. Signs you in to CGA in the browser (free account).
2. Configures the AI tools installed on this computer.
3. Picks a project and prints your first prompt.

Then just ask your AI:

> Build a membership points system: members earn 1 point per NT$100 spent, admins can adjust points. Deploy it to dev.

## Example prompts

- "Add an orders table. Members can only see their own orders; only admins can change the status."
- "Use the e-commerce + ECPay template and deploy it."
- "Send a LINE message to the customer when an order is paid."
- "Build my React app and deploy it, then connect the custom domain shop.example.com."
- "The checkout API returns 500 — check the API logs and fix it."
- "Show me the production deploy plan."

## What your AI can do

| Area | Capabilities |
| --- | --- |
| Database & API | Tables, relations, indexes and row-level permissions (owner-only rows, admin-only fields). Dev deploys in ~2–3 minutes. REST with OpenAPI, GraphQL, realtime WebSocket |
| Server logic | Workflows: multi-step writes, validation, custom endpoints, scheduled jobs, webhooks. SQL-backed APIs |
| Sign-in | Email / password, Google, GitHub, LINE, Facebook, Apple |
| Connectors | Payments (ECPay, Stripe), messaging (LINE, Telegram, Twilio, SendGrid, Gmail, push notifications), AI (OpenAI, Claude, Gemini), Google Sheets, image recognition and more. Keys are entered by you in the console and never pass through the AI |
| Websites | Static sites (Vite, React…) and SSR (Next.js, Astro, SvelteKit, Nuxt) on Cloudflare, with custom domains |
| Operations | API logs for debugging, backups and restore, CSV import / export, file storage with CDN, team members, usage |
| Templates | 8 complete solutions: points membership, e-commerce + ECPay, event sign-up, booking, message board, CMS, help desk, voting |

## Safe by design

- **Production goes through a deploy plan.** Changes that delete data must be approved by the project owner in the console — the AI cannot approve them.
- **Risky actions need your OK in chat** (deleting, restoring, going public, touching production).
- **Secrets never reach the AI.** Connector keys, OAuth secrets and JWT keys are entered in the console.
- **Credentials stay in your OS keychain.**

## Supported AI tools

`setup` configures these automatically: **Claude Code · Cursor · VS Code · Codex CLI · Gemini CLI · Claude Desktop**

Any other MCP client:

```json
{
  "mcpServers": {
    "cga": { "command": "npx", "args": ["-y", "cga-mcp@latest", "--mcp-server"] }
  }
}
```

Sign in once with `npx -y cga-mcp@latest auth login`.

Only the core tools (36) are loaded by default to keep your AI's context small. The AI loads more groups — workflows, SQL, sites, connectors, backups and others — when it needs them.

## Install

| Method | Command |
| --- | --- |
| npx (recommended) | `npx -y cga-mcp setup` |
| npm | `npm install -g cga-mcp` |
| Homebrew / Scoop / binary | See [releases](https://github.com/codegenapps/cga-mcp-releases/releases) |

macOS (arm64 / x64), Linux (arm64 / x64), Windows (x64). Node.js 16+ for npm / npx.

## Pricing

Start free with a dev environment. Paid plans add a production environment, daily backups and higher limits — see [pricing](https://codegenapps.com/pricing).

## Links

[Website](https://codegenapps.com) · [Docs](https://doc.codegenapps.com) · [Console](https://cgapps.dev) · [Contact](https://codegenapps.com/contact)

## License

Proprietary — free to use with a CGA account. See [LICENSE](LICENSE).

---

## 繁體中文

**讓你的 AI 寫程式助手，幫你把後端做好、顧好。**

cga-mcp 讓 Claude Code、Cursor、Codex、Gemini CLI、VS Code、Claude Desktop 直接操作 [CodeGenApps（CGA）](https://codegenapps.com)。
用一般的話描述你的 App，AI 就會設計資料庫、設定權限、部署 REST / GraphQL API，並把網站發佈上線。正式環境的每一個變更都要經過你同意。

![示範：Claude Code 用 cga-mcp 做出會員集點 API](https://raw.githubusercontent.com/codegenapps/cga-mcp-releases/refs/heads/main/assets/demo.gif)

<sub>真實的 Claude Code 工作階段（正式站 cgapps.dev，部署等待已快轉）：建立專案 → 資料表與權限 → 部署 → 管理員專用的工作流程 → 測試 API 與權限。</sub>

### 一分鐘上手

```bash
npx -y cga-mcp setup
```

1. 在瀏覽器登入 CGA（免費帳號即可）。
2. 自動設定這台電腦上的 AI 工具。
3. 選擇專案，並印出第一句可以對 AI 說的話。

接著直接跟 AI 說：

> 幫我做一個會員集點系統：每消費 100 元得 1 點，管理員可以調整點數。部署到測試環境。

### 範例指令

- 「新增訂單表，會員只能看到自己的訂單，只有管理員能改狀態。」
- 「用電商 + 綠界範本建立並部署。」
- 「訂單付款完成時，用 LINE 通知顧客。」
- 「把我的 React 專案 build 後部署，再綁定自訂網域 shop.example.com。」
- 「結帳 API 回 500，幫我看 API 紀錄並修好。」
- 「給我看正式環境的部署計畫。」

### AI 可以幫你做的事

| 類別 | 內容 |
| --- | --- |
| 資料庫與 API | 資料表、關聯、索引、逐筆權限（只能看自己的資料、只有管理員能改的欄位）。測試環境約 2–3 分鐘部署完成。REST（含 OpenAPI）、GraphQL、即時 WebSocket |
| 伺服器端邏輯 | 工作流程：多步驟寫入、檢查、自訂端點、排程、webhook。用 SQL 建立 API |
| 登入 | 帳號密碼、Google、GitHub、LINE、Facebook、Apple |
| 第三方連接器 | 金流（綠界、Stripe）、通知（LINE、Telegram、Twilio、SendGrid、Gmail、App 推播）、AI（OpenAI、Claude、Gemini）、Google 試算表、圖片辨識等。金鑰由你在後台填寫，不會經過 AI |
| 網站 | 靜態網站（Vite、React…）與 SSR（Next.js、Astro、SvelteKit、Nuxt）部署到 Cloudflare，可綁自訂網域 |
| 維運 | 用 API 紀錄除錯、備份與還原、CSV 匯入匯出、檔案儲存（CDN）、團隊成員、用量查詢 |
| 範本 | 8 個完整方案：會員集點、電商 + 綠界、活動報名、預約、留言板、CMS、客服工單、投票 |

### 安全設計

- **上正式環境要經過部署計畫**：會刪除資料的變更，必須由專案擁有者在後台核准，AI 不能代為核准。
- **高風險操作要你在對話中同意**：刪除、還原、公開、動到正式環境。
- **金鑰不經過 AI**：連接器金鑰、社群登入密鑰、JWT 密鑰都在後台填寫。
- **登入憑證存在系統鑰匙圈**。

### 支援的 AI 工具與安裝

`setup` 會自動設定：**Claude Code、Cursor、VS Code、Codex CLI、Gemini CLI、Claude Desktop**。其他 MCP 客戶端請用上方的 JSON 設定，並先執行 `npx -y cga-mcp@latest auth login` 登入。
預設只載入 36 個核心工具，節省 AI 的 context；需要工作流程、SQL、網站、連接器、備份等功能時，AI 會自己載入。

支援 macOS（arm64 / x64）、Linux（arm64 / x64）、Windows（x64）；npm / npx 需要 Node.js 16 以上。

### 方案

免費方案就能使用測試環境；付費方案提供正式環境、每日備份與更高的用量上限，詳見[方案與價格](https://codegenapps.com/pricing)。

### 連結

[官網](https://codegenapps.com) · [文件](https://doc.codegenapps.com) · [後台](https://cgapps.dev) · [聯絡我們](https://codegenapps.com/contact)
