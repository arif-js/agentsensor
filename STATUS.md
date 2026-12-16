# STATUS: agentsensor-mcp

> Working state for agents. Read at the start of every session, update before you finish (session protocol: `../../../../AGENTS.md`). Lifecycle and deployment facts (track, live URL, host, published version) live in `../../../STATUS.md`, row **agentsensor-mcp**. Durable rules live in `AGENTS.md`.

_Last updated: 2026-12-16 by Claude (Claude Duet)_

## Snapshot

| Field | Value |
| :--- | :--- |
| Stage | Live (Pre-release) |
| Version | 0.1.2 (source: `package.json`) |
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

### 2026-12-16 · Claude (Claude Duet) · Server version fix
- Changed: `src/mcp.ts` now reads the MCP `serverInfo.version` from `package.json` (was hard coded `0.1.0`, so 0.1.1 and 0.1.2 reported 0.1.0). Added a test that it matches `package.json`.
- Also today, on Glama (not in this repo): the 0.1.2 build failed with a dropped connection during `npm install`; Node version set to 22, rebuilt, and Glama release 0.1.2 created.
- Verified: `npm run lint`, `npm run typecheck`, `npm test` (14/14), `npm run build`; built server reports 0.1.2 on Node 20 and 22.
- Follow ups: users get the fix only with the next npm publish and Glama release (Arif to decide). Workspace `STATUS.md` row not touched (no version or publish fact changed).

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
