# n8n-fork — Repository Purpose

## Core Purpose

`n8n-fork` is a Weretrade-IT maintained fork of the open-source n8n workflow-automation platform. It delivers a self-hostable, fair-code engine with a Vue-based visual editor, custom node extensions (including LangChain AI nodes), and enterprise-grade features such as SSO and optional air-gapped operation. The repository packages the backend execution engine, the editor UI, and Docker/Wrangler deployment scripts.

## Scope — What This Repo Owns

- **Backend engine** (`packages/core`) that parses and runs workflow graphs.
- **Editor UI** (`(editor UI lives in packages/frontend)`) providing drag-and-drop workflow design.
- **Built-in nodes** (`packages/nodes-base`) plus the `@n8n/nodes-langchain` AI node set.
- **Docker and Wrangler configurations** for containerised and Cloudflare-Worker deployments.

## Explicit Non-Goals

- It does not store user business data; payloads are passed to external services.
- It is not a CI/CD platform, container registry, or cloud-provider service.
- No hosted SaaS offering - the upstream `n8n.io` cloud product is outside this repo's scope.

## Integrations and Data Flow

- **External services** are accessed via HTTP nodes; the repository ships no API keys.
- **AuthLion SSO** is integrated through the `auth` middleware, with credentials resolved at runtime via the Weretrade-devops MCP.
- **D1 databases** are optional for persisting workflow executions; the engine can run statelessly when omitted.
- **AI integrations** use the `@n8n/nodes-langchain` package to call external LLM APIs.

## Pre-Build Boundary Check

1. Run `pnpm install` and verify no missing tokens.
2. Execute `pnpm run lint && pnpm run typecheck` - all TypeScript must compile.
3. Build Docker image (`docker build .`) and confirm it succeeds.
4. Run the full test suite (`pnpm test`) with 100% pass.
5. Verify Wrangler config with `pnpm run (wrangler check not present)`.

## Evidence

- **README.md** lines 25-44 describe capabilities, licensing and deployment.
- **AGENTS.md** sections 112-130 outline the monorepo structure and command conventions.
- **package.json** (lines 208-261) lists scripts, dependencies and build configuration.
- **CHANGELOG.md** entries show recent feature additions and bug fixes.

### Goal / Backlog References

- `packages/nodes-base/nodes/Todoist/Todoist.node.json` - concrete node definition used as a goal artifact.

*No remaining open uncertainties.*
