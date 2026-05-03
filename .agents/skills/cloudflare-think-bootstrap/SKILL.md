---
name: cloudflare-think-bootstrap
description: 'Bootstrap or scaffold a first-version Cloudflare Think project on Cloudflare Workers. Use when creating or adapting a Think agent, React chat UI, wrangler bindings, workspace tools, persistent memory, client tools, lifecycle hooks, sub-agents, sandbox execute tool, or browser tooling. 適用於快速建立第一版 Cloudflare Think 專案。'
argument-hint: 'Describe the product goal, must-have capabilities, deployment target, and whether to scaffold from scratch or adapt an existing repo.'
---

# Cloudflare Think Bootstrap

Create a practical first version of a Cloudflare Think project quickly, while keeping the result extensible.

Use this skill when the user wants any of the following:
- Start a new Think project from scratch
- Turn an existing Workers or Vite app into a Think app
- Add common Think capabilities without designing the architecture from zero
- Produce a first shippable baseline before deeper customization

Do not use this skill when:
- The task is only a small isolated bug fix in an already-established Think app
- The user needs a generic Cloudflare Workers project without Think
- The user needs a reusable always-on coding rule rather than a one-off workflow

## Default Outcome

Unless the user asks otherwise, produce a baseline that includes:
- A `Think<Env>` server agent wired through `routeAgentRequest`
- A minimal React chat client using `useAgent()` and `useAgentChat()`
- A valid `wrangler.jsonc` Durable Object + AI binding setup
- A buildable Vite + TypeScript project structure
- One clear path for future expansion instead of speculative abstractions

## Inputs To Gather

Collect only the minimum required inputs before editing:
1. Is this a new project or an existing repo to adapt?
2. Which baseline shape fits best: simple chat, coding/workspace agent, browser-assisted agent, or orchestrated multi-agent workflow?
3. Which capabilities are required in v1 versus optional later?
4. Are there environment constraints that block the recommended baseline, especially Node version, Wrangler, bindings, or account features?

If the user request is underspecified, assume:
- Start with a minimal chat-capable Think app
- Add only the capabilities explicitly requested
- Keep file layout conventional: `src/server.ts`, `src/client.tsx`, `wrangler.jsonc`, `vite.config.ts`

## Procedure

1. Inspect the current workspace shape.
Determine whether Think is already present, whether React/Vite already exist, and which files currently own server bootstrap, client UI, and Cloudflare bindings.

2. Choose the smallest viable project shape.
Use the scenario matrix in [project shapes](./references/project-shapes.md). Prefer the lightest shape that still satisfies the ask.

3. Establish the runnable baseline first.
Create or align these pieces before adding extras:
- Think subclass with `getModel()`
- `routeAgentRequest` fetch handler
- React chat client
- `wrangler.jsonc` DO + AI bindings
- scripts for local dev, build, and deploy when missing

4. Add capabilities in dependency order.
Use [Think capabilities](./references/think-capabilities.md) and layer features only after the baseline works:
- `configureSession()` for persistent memory, compaction, search, and context blocks
- `getTools()` for custom server tools
- client-side `clientTools` for browser-only capabilities
- lifecycle hooks when turn-time control or observability is actually needed
- sub-agents or programmatic turns when orchestration is part of the requirement
- execute/browser/extension tooling only when the use case justifies their extra bindings and packages

5. Keep the first version opinionated and narrow.
Avoid adding extension loading, MCP, browser rendering, or sandbox execution unless the user asked for them or the task clearly depends on them.

6. Validate immediately after meaningful edits.
Prefer the narrowest available check:
- build
- typecheck
- targeted config sanity check
- if no executable validation exists, review the changed files for path, frontmatter, and binding consistency

7. Finish with explicit assumptions and next-step gaps.
Call out any of the following that remain unresolved:
- final model choice
- production auth or multi-tenant routing
- approval UX for sensitive tools
- persistence/search/compaction policy
- browser or sandbox bindings not yet added

## Branching Rules

### Minimal chat baseline
Choose this when the user mainly wants a working Think starter.
- Implement `getModel()`
- Keep `getSystemPrompt()` simple or omit it until needed
- Use only built-in workspace tools
- Stop after the app builds and the client connects

### Persistent assistant baseline
Choose this when the user mentions memory, durable behavior, long conversations, summaries, or search.
- Add `configureSession()`
- Prefer a read-only identity block plus one writable memory block
- Mention that context blocks replace `getSystemPrompt()` assembly when used

### Coding/workspace assistant baseline
Choose this when the agent needs to read or change project files, run code, or manage a repo.
- Start with built-in workspace tools
- Add execute tool only if sandboxed code execution is required
- Add tool approval rules for destructive or sensitive actions

### Browser-assisted baseline
Choose this when the user needs browser state, screenshots, scraping, or page automation.
- Prefer client tools for browser-local capabilities first
- Use Think browser tools only when CDP/browser rendering is necessary on the server side
- Ensure required bindings exist before wiring browser tools

### Orchestrated or proactive baseline
Choose this when the user asks for delegation, scheduled turns, follow-up jobs, or child agents.
- Use sub-agents for parent-child RPC streaming
- Use `saveMessages()` or `continueLastTurn()` for proactive or chained turns
- Keep abort and recovery behavior explicit

## Quality Bar

The first version is complete only if:
- The generated structure matches the chosen project shape
- Bindings, imports, and package usage are internally consistent
- The agent can plausibly complete a chat turn with the configured model path
- Optional capabilities are wired end-to-end, not only partially added
- Validation was attempted and the result is reported accurately

## Common Failure Modes

- Adding `configureSession()` without realizing it changes prompt assembly semantics
- Wiring execute or browser tools without the required `worker_loaders` or browser bindings
- Adding client tools without a client-side execution path or approval handling
- Choosing sub-agents when simple tools or `saveMessages()` would be enough
- Adding too many v1 features and ending up with an unverified scaffold

## Output Format

When using this skill, conclude with:
1. What baseline was chosen and why
2. What was added now versus deferred
3. Which validation was run
4. Which assumptions should be confirmed next