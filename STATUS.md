# STATUS: agentsensor-mcp

> Working state for agents. Read at the start of every session, update before you finish (session protocol: `../../../../AGENTS.md`). Lifecycle and deployment facts (track, live URL, host, published version) live in `../../../STATUS.md`, row **agentsensor-mcp**. Durable rules live in `AGENTS.md`.

_Last updated: 2026-12-23 by Claude (Claude Code)_

## Snapshot

| Field | Value |
| :--- | :--- |
| Stage | Live (Pre-release) |
| Version | 0.1.5 (source: `package.json`) |
| Branch | main |
| Lifecycle row | `../../../STATUS.md` → agentsensor-mcp |

## Current focus

- None set yet. Take it from Arif's request and record it here.

## In progress

- None recorded.

## Waiting on Arif

- None recorded.

## Next up

- [ ] Graduate toward a stable 1.0 based on user feedback (portfolio target).

## Known issues

- The e2e test "auto-injects the browser sensor into /@vite/client" needs `npm run build` first (it fails on a fresh clone with no `dist/`). CI builds before testing, so CI is unaffected.

## Session log

### 2026-12-23 · Claude (Claude Code) · Security dependency updates
- Changed: combined Dependabot PRs #2, #3, #4, #5, #6, #7 in one lockfile update. Updates cross-spawn, body-parser, hono, @hono/node-server and fast-uri, plus dev tool vite.
- Verified: lint, typecheck, build and tests pass; `npm audit` reports 0 vulnerabilities. No version bump: a fresh npm install of the published version already resolves the fixed versions.

### 2026-12-23 · Claude (Claude Code) · Release skill sync
- Changed: synced the `release-mcp-package` skill from the workspace master. The Glama step now says to check the build steps for a fixed npm version. Updated the GitHub description and topics.
- Verified: `sync_kits.sh --check` is clean. Docs only, no code change.

### 2026-12-23 · Claude (Claude Code) · Dependabot config
- Changed: added `.github/dependabot.yml` (weekly npm, monthly GitHub Actions, minor and patch updates grouped).
- Verified: YAML parses; no code changed. Dependabot starts once this is on the default branch.
- Follow ups: none.

### 2026-12-16 · Claude (Claude Duet) · Release 0.1.5
- Changed: bumped `package.json`, `package-lock.json` and `server.json` (both fields) to 0.1.5, with Arif's approval. Glama had published a 0.1.4 build of the 0.1.3 code, and Glama can't reuse a version number, so 0.1.5 brings npm, the MCP Registry, GitHub and Glama back to one version. No code changes.
- Verified: `npm run lint`, `npm run typecheck`, `npm run build`, `npm test` (14/14). The built server reports `serverInfo.version` 0.1.5.
- Follow ups: Glama releases only from GitHub releases; see the release skill.

### 2026-12-16 · Claude (Claude Duet) · Release 0.1.3
- Changed: bumped `package.json`, `package-lock.json` and `server.json` (both fields) to 0.1.3, with Arif's approval, so the server version fix reaches npm, the MCP Registry and Glama. Tagged `v0.1.3`.
- Verified: `npm run lint`, `npm run typecheck`, `npm run build`, `npm test` (14/14). `mcp-publisher validate` not run (not installed here); CI validates `server.json`.
- Follow ups: workspace `Web & Others/STATUS.md` and `AGENTS.md` version rows still say 0.1.2 (outside this repo).

### 2026-12-16 · Claude (Claude Duet) · Server version fix
- Changed: `src/mcp.ts` now reads the MCP `serverInfo.version` from `package.json` (was hard coded `0.1.0`, so 0.1.1 and 0.1.2 reported 0.1.0). Added a test that it matches `package.json`.
- Also today, on Glama (not in this repo): the 0.1.2 build failed with a dropped connection during `npm install`; Node version set to 22, rebuilt, and Glama release 0.1.2 created.
- Verified: `npm run lint`, `npm run typecheck`, `npm test` (14/14), `npm run build`; built server reports 0.1.2 on Node 20 and 22.
- Follow ups: users get the fix with the 0.1.3 release (see entry above). Workspace `STATUS.md` row not touched (no version or publish fact changed).

### 2026-12-13 · Claude (Cowork) · Agent setup
- Changed: created this `STATUS.md` from git history and `Web & Others/STATUS.md`; other agent files touched: CLAUDE.md, GEMINI.md.
- Verified: not run (documentation only, no code changed).
- Follow ups: the open items above.
- Recent commits at setup time:
  - `2026-12-13 9c0c6e5 ci: standardize publish/CI pipelines, upgrade actions to v7, validate server.json`
  - `2026-12-13 fbc4856 fix: set repository.source to github in server.json for MCP Registry schema`
  - `2026-12-13 6bf81ea chore: release 0.1.2 and publish to Official MCP Registry`
  - `2026-10-20 7d474c8 chore: remove smithery config (agentsensor is a local stdio devtool)`
  - `2026-10-20 c418f1f docs: add Glama score badge`

## Earlier history

- None yet.
