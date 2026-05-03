# Project Shapes

Use this matrix to choose the smallest Cloudflare Think baseline that fits the ask.

## Shape 1: Minimal Chat App

Use when:
- The user wants a first working Think app
- The goal is to prove chat, streaming, and Durable Object wiring

Core files:
- `src/server.ts`
- `src/client.tsx`
- `wrangler.jsonc`
- `vite.config.ts`
- `index.html`

Required pieces:
- `Think<Env>` subclass
- `getModel()` using Workers AI
- `routeAgentRequest()` fetch routing
- `useAgent()` + `useAgentChat()` client hookup
- AI binding and Durable Object migration in Wrangler config

Prefer this by default.

## Shape 2: Persistent Assistant

Use when the user wants memory, durable context, search, or long-running conversations.

Add on top of Shape 1:
- `configureSession()`
- At least one read-only identity context block
- At least one writable memory block
- Optional prompt caching or compaction

Notes:
- Once context blocks are used, Think assembles the system prompt from them instead of `getSystemPrompt()`.
- This is usually the right next step after the minimal baseline.

## Shape 3: Coding / Workspace Agent

Use when the agent must inspect or modify files, interact with a repo, or do multi-step coding work.

Add on top of Shape 1 or 2:
- Built-in workspace tools are available automatically
- Custom `getTools()` only for domain actions not covered by workspace tools
- Optional execute tool for sandboxed JavaScript workflows

Use execute only when the task needs code execution or isolated multi-step tooling. Built-in workspace tools are often enough for v1.

Extra requirements for execute tool:
- `@cloudflare/codemode`
- `worker_loaders` binding
- Optional workspace-backed state when richer filesystem access is needed in the sandbox

## Shape 4: Browser-Assisted Agent

Use when browser-only state or automation is required.

Two options:
- Client tools: best for browser APIs like clipboard, timezone, local UI state, lightweight approvals
- Think browser tools: best for server-driven page automation, screenshots, scraping, CDP workflows

Prefer client tools first when the interaction naturally belongs in the browser tab.

Extra requirements for Think browser tools:
- `@cloudflare/codemode`
- `worker_loaders` binding
- Browser Rendering binding or a custom CDP endpoint

## Shape 5: Orchestrated / Multi-Agent System

Use when the user needs delegation, background turns, scheduled actions, or parent-child specialization.

Add on top of earlier shapes:
- `subAgent()` + child `chat()` for RPC streaming
- `saveMessages()` for proactive turns
- `continueLastTurn()` for continuation after tool results or recovery
- explicit recovery/abort policy when long-running work matters

Prefer this only when there is a clear orchestration need. Do not introduce sub-agents just to keep files small.

## Practical Selection Rules

- If the ask says "just get Think working": Shape 1.
- If the ask says "remember", "search history", or "durable memory": Shape 2.
- If the ask says "coding agent", "workspace", "sandbox", or "repo": Shape 3.
- If the ask says "browser", "screenshot", "web page", or "client capability": Shape 4.
- If the ask says "delegate", "sub-agent", "scheduled", or "proactive": Shape 5.

When multiple shapes apply, layer them in this order:
1. Shape 1
2. Shape 2
3. Shape 3 or 4
4. Shape 5