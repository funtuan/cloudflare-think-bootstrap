# cloudflare-think-bootstrap

[English](./README.md)

這個 repository 提供一個 GitHub Copilot skill，名稱是 `cloudflare-think-bootstrap`。

它的目的很直接：幫助 AI agent 在 Cloudflare Workers 上快速建立 Cloudflare Think 專案的第一個可用版本，避免每次都從零重新設計整體架構。

## Cloudflare Think 是什麼？

Cloudflare Think 是 Cloudflare 提供的一套 AI agent 開發框架，用來在 Workers 上建構以對話為核心的應用。實務上，它提供了較完整的基礎能力，例如串流回應、工具呼叫、可持久化的對話狀態，以及後續可擴充的 client tool 或 browser tool 整合。

如果想看官方背景與產品脈絡，可以參考 Cloudflare 的介紹文章：

- [Project Think: agents built for Cloudflare Workers](https://blog.cloudflare.com/project-think/)

## 這個 Skill 會做什麼

這個 skill 會幫助 GitHub Copilot 根據需求，選擇並建立最小可行的 Think 專案基線。

它主要支援這類工作：

- 從零開始建立新的 Think 專案
- 把既有的 Workers 或 Vite 專案改造成 Think 專案
- 建立 `Think<Env>` server 與 `routeAgentRequest()` 路由
- 建立最小 React chat client
- 補上 `wrangler.jsonc` 的 Durable Object 與 AI bindings
- 視需求加入持久化記憶、workspace tools、client tools、lifecycle hooks、browser tooling 或 sub-agents

這個 skill 的設計重點是先得到一個可快速驗證的 v1，而不是一開始就加入過多抽象或過度設計。

## 這個 Repository 不是什麼

這個 repository 不是一個可以直接執行的 Cloudflare Think app 範本。

它提供的是技能定義與參考文件，讓 AI coding agent 可以據此生成或調整 Think 專案。主要內容位於 `.agents/skills/cloudflare-think-bootstrap/SKILL.md`。

## 預設產出

如果使用者沒有另外指定，這個 skill 會引導 agent 產出以下基線：

- 一個 `Think<Env>` server agent
- 透過 `routeAgentRequest()` 進行 request routing
- 使用 `useAgent()` 與 `useAgentChat()` 的最小 React client
- 合法的 `wrangler.jsonc` Durable Object 與 AI binding 設定
- 可建置的 Vite + TypeScript 專案結構

## 支援的專案形態

這個 skill 會協助 agent 在幾種基線中做選擇：

- 最小 chat app
- 具持久化記憶的 assistant
- coding 或 workspace agent
- browser-assisted agent
- orchestrated 或 multi-agent workflow

原則是先選出最輕量、但足以滿足需求的形態，再依照依賴順序往上加功能。

## Repository 結構

```text
.agents/
  skills/
    cloudflare-think-bootstrap/
      SKILL.md
      references/
        project-shapes.md
        think-capabilities.md
```

## 什麼情況適合使用

適合用在你希望 AI agent：

- 快速建立第一版 Think app
- 把既有專案轉成 Think 架構
- 在不從零設計整體系統的情況下加入常見 Think 能力
- 先做出一個務實可交付的 v1，再逐步擴充

不適合用在：

- 已成熟 Think app 中的小型孤立 bug fix
- 不需要 Think 的一般 Workers 專案
- 想定義長期固定規則，而不是一次性的 bootstrap 工作流

## 使用方式

將這個 repository 放在 Copilot agent 可存取的 workspace 中，然後以明確的產品需求呼叫 `cloudflare-think-bootstrap` skill，例如：

- 是新專案還是既有 repo
- 想要哪一種 baseline shape
- v1 必備能力有哪些
- 部署或環境上的限制是什麼

這個 skill 的設計原則是先蒐集最少但足夠的資訊，再開始產生或調整程式碼。

## 參考資料

- [Cloudflare Project Think announcement](https://blog.cloudflare.com/project-think/)
- [Skill 定義](./.agents/skills/cloudflare-think-bootstrap/SKILL.md)
- [Project shapes 參考](./.agents/skills/cloudflare-think-bootstrap/references/project-shapes.md)
- [Think capabilities 參考](./.agents/skills/cloudflare-think-bootstrap/references/think-capabilities.md)