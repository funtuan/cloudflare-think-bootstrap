# cloudflare-think-bootstrap

[繁體中文說明](./README.zh-TW.md)

This repository provides a GitHub Copilot skill named `cloudflare-think-bootstrap`.

Its purpose is simple: help an agent bootstrap a practical first version of a Cloudflare Think project on Cloudflare Workers without re-designing the architecture from scratch every time.

## What Is Cloudflare Think?

Cloudflare Think is Cloudflare's agent framework for building AI applications on Workers. In practical terms, it gives you a structured way to build chat-oriented agents with streaming responses, tool calling, durable conversation state, and optional client or browser capabilities.

If you want the official background and product context, see the Cloudflare announcement:

- [Project Think: agents built for Cloudflare Workers](https://blog.cloudflare.com/project-think/)

## What This Skill Does

This skill helps GitHub Copilot choose and scaffold the smallest viable Think baseline for a user's request.

It is designed to support tasks such as:

- starting a new Think project from scratch
- adapting an existing Workers or Vite app into a Think app
- wiring a `Think<Env>` server with `routeAgentRequest()`
- setting up a minimal React chat client
- adding `wrangler.jsonc` bindings for Durable Objects and AI
- layering optional capabilities such as persistent memory, workspace tools, client tools, lifecycle hooks, browser tooling, or sub-agents

The skill intentionally pushes toward a narrow first version that can be validated quickly.

## What This Repository Is Not

This repository is not a ready-to-run Cloudflare Think application template.

Instead, it contains the instructions and references that help an AI coding agent generate or adapt one. The main artifact is the skill definition at `.agents/skills/cloudflare-think-bootstrap/SKILL.md`.

## Default Outcome

Unless the user asks for something else, the skill guides the agent toward a baseline that includes:

- a `Think<Env>` server agent
- request routing through `routeAgentRequest()`
- a minimal React client using `useAgent()` and `useAgentChat()`
- a valid `wrangler.jsonc` Durable Object plus AI binding setup
- a buildable Vite and TypeScript structure

## Project Shapes Supported

The skill helps the agent choose among several baseline shapes:

- Minimal chat app
- Persistent assistant
- Coding or workspace agent
- Browser-assisted agent
- Orchestrated or multi-agent workflow

The goal is to start with the lightest shape that satisfies the request, then add capabilities in dependency order.

## Repository Layout

```text
.agents/
  skills/
    cloudflare-think-bootstrap/
      SKILL.md
      references/
        project-shapes.md
        think-capabilities.md
```

## When To Use This Skill

Use it when you want an AI agent to:

- scaffold a first Think app quickly
- convert an existing app into a Think-based app
- add common Think capabilities without deciding the full architecture from zero
- produce a practical v1 before deeper customization

Avoid using it for:

- a small isolated bug fix in an established Think app
- a generic Workers project that does not use Think
- a permanent coding rule instead of a one-off bootstrap workflow

## How To Use

Place this repository in a workspace that your Copilot agent can access, then invoke the `cloudflare-think-bootstrap` skill with a concrete product goal and the minimum required constraints, for example:

- new project or existing repo
- desired baseline shape
- must-have v1 capabilities
- deployment or environment constraints

The skill is written to ask for only the minimum information needed before generating code.

## References

- [Cloudflare Project Think announcement](https://blog.cloudflare.com/project-think/)
- [Skill definition](./.agents/skills/cloudflare-think-bootstrap/SKILL.md)
- [Project shapes reference](./.agents/skills/cloudflare-think-bootstrap/references/project-shapes.md)
- [Think capabilities reference](./.agents/skills/cloudflare-think-bootstrap/references/think-capabilities.md)