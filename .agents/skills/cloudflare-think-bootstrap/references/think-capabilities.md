# Think Capabilities

This reference condenses the core Think concepts that matter when scaffolding a first version quickly.

## Core Runtime

Think is an opinionated chat agent base class for Cloudflare Workers.

Baseline responsibilities Think already handles:
- chat protocol and streaming
- message persistence in Durable Object SQLite
- resumable responses
- tool execution loop
- client tool integration
- workspace file tools

The smallest useful server shape is:
- subclass `Think<Env>`
- implement `getModel()`
- route requests through `routeAgentRequest()`

## Minimal Dependencies

Typical baseline packages:
- `@cloudflare/think`
- `@cloudflare/ai-chat`
- `agents`
- `ai`
- `@cloudflare/shell`
- `zod`
- `workers-ai-provider`
- `react` and `react-dom`

Optional packages:
- `@cloudflare/codemode` for execute tool or browser tools

Environment expectation from the official docs:
- Node.js 24+

## Session and Memory

Use `configureSession(session)` when the first version needs persistent memory or richer conversation management.

Common session additions:
- identity/context blocks
- writable memory blocks
- compaction
- cached prompt
- search
- skills

Important behavior:
- when context blocks are configured, Think builds the system prompt from them rather than from `getSystemPrompt()`

## Tool Model

Every Think agent gets built-in workspace tools automatically:
- `read`
- `write`
- `edit`
- `list`
- `find`
- `grep`
- `delete`

Use `getTools()` for custom server tools.

Useful branching rule:
- If built-in workspace tools already cover the ask, do not add a custom abstraction yet.

Tool merge order matters when debugging collisions:
1. workspace tools
2. `getTools()`
3. session tools
4. extension tools
5. MCP tools
6. client tools
7. caller tools for sub-agent turns

## Execute Tool

Use `createExecuteTool()` when the model must run sandboxed JavaScript or orchestrate richer multi-step work.

Requirements:
- `@cloudflare/codemode`
- `worker_loaders` binding

Good fit:
- coding agents
- analysis tasks needing code execution
- workflows that benefit from isolated sandbox state

Poor fit for v1:
- simple chat bots
- cases where workspace tools alone are enough

## Client Tools

Client tools execute in the browser, not on the server.

Use them for:
- timezone
- clipboard
- browser-local UI state
- lightweight approvals
- client-side capabilities that cannot run inside the Worker

Flow:
1. client sends tool schemas
2. Think merges them with server tools
3. model calls a client tool
4. client executes it and returns the result
5. Think persists the result and usually auto-continues

Concurrency options exist for overlapping user submits:
- `queue`
- `latest`
- `merge`
- `drop`
- `debounce`

## Lifecycle Hooks

Use hooks only when the default loop is not enough.

Most relevant hooks for first-version work:
- `beforeTurn()` for turn-level overrides such as model, active tools, or max steps
- `beforeStep()` for step-sensitive behavior
- `beforeToolCall()` for gating or rewriting tool input
- `afterToolCall()` for metrics and failure handling
- `onStepFinish()` for usage or reasoning summaries
- `onChatResponse()` for post-turn follow-up actions
- `onChatError()` for error shaping

High-value rules:
- prefer `beforeTurn()` for turn-wide behavior
- keep `beforeStep()` fast and local
- use `beforeToolCall()` for approvals, sanitization, blocking, or substitution
- avoid `onChunk()` unless you truly need per-token observation

## Sub-Agents and Programmatic Turns

Use sub-agents when a parent should delegate to a specialized child and stream its results.

Use `saveMessages()` when the agent should start a turn without a live chat submit, such as:
- scheduled jobs
- webhook-driven turns
- follow-up actions after a completed turn

Use `continueLastTurn()` when resuming an assistant turn after tool results or recovery.

Important design rule:
- prefer simple tools over sub-agents unless specialization, isolation, or orchestration is clearly needed

Recovery notes:
- chat recovery is enabled by default in Think
- long-running or delegated flows should still make abort/recovery expectations explicit

## Browser Tools and Extensions

Server-side browser tools are available when CDP/browser rendering is actually needed.

Requirements:
- `@cloudflare/codemode`
- `worker_loaders` binding
- browser binding or CDP URL

Extensions are useful when the model must load new namespaced tools dynamically.

Do not add browser tools or extensions to v1 unless the requirement clearly needs them.

## First-Version Completion Checks

Before calling a bootstrap complete, verify:
- server entry routes through `routeAgentRequest()`
- client is wired to the same agent name
- wrangler bindings match the code
- required optional bindings exist for any advanced tools added
- the project builds or typechecks, if the environment allows it