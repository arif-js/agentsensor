# AGENTS.md: AgentSensor (agentsensor-mcp)

<!-- agent-protocol:start -->
> **Agent protocol (Apps for All).** Before any change, read in order: `../../../../AGENTS.md` (portfolio rules and session protocol), `../../../AGENTS.md` and `../../../STATUS.md` (lifecycle row: **agentsensor-mcp**), this file, then `STATUS.md` in this folder (working state). Before you finish: run the checks in this file, add a session log entry to `STATUS.md`, and update the workspace `STATUS.md` row if a version, track, deploy or publish fact changed.
<!-- agent-protocol:end -->

This is the single source of agent instructions for every tool. `CLAUDE.md` and `GEMINI.md` only point here. Edit this file, never those.

## 1. What this is

AgentSensor is a zero config runtime and browser error sensor for AI coding agents. `agentsensor run -- <dev command>` wraps a dev server, captures server, bundler and browser crashes, source maps them to `file:line:column`, and exposes them to MCP clients. Published on npm as `agentsensor-mcp` (MIT), listed on Glama and the Official MCP Registry. Stage: Live (Pre-release, 0.1.x). Node >= 18.17, TypeScript, ESM.

## 2. Source of truth docs

- `README.md`: user facing behavior, supported stack, MCP tool list. Keep it in sync with the code.
- `server.json`: MCP Registry metadata. Its version must match `package.json`.
- `glama.json`: Glama listing.

## 3. Commands

```
npm install
npm run typecheck
npm run lint
npm test
npm run build
```

Try the bundled broken app (see README "Try the included broken app") to check end to end behavior after changing capture or parsing.

## 4. Architecture map

- `src/cli.ts`: `agentsensor` binary, wraps the child process and enables `--enable-source-maps`.
- `src/mcp.ts`: `agentsensor-mcp` stdio MCP server and its tools and server instructions.
- `src/parser.ts`: turns terminal and browser output into structured errors, strips runner prefixes, collapses `node_modules` frames.
- `src/store.ts`: `.agentsensor/status.json`, the open vs resolved board.
- `src/register.ts`: runtime hooks injected into the child process.
- `src/types.ts`: shared types.
- `test/agentsensor.test.ts`: Vitest suite. `examples/broken-app/`: manual end to end fixture.

## 5. Non negotiable rules

- 100% local: no network calls, no telemetry, no accounts, no background daemons.
- Zero code changes for users: never require an SDK import or config file to work.
- Stdout of the MCP server is the protocol channel. Log to stderr only.
- `.agentsensor/` is user state. Never commit it in this repo or in examples.

## 6. Conventions

- Biome for lint and format (`npm run format`). TypeScript strict, ESM imports.
- Every parser change needs a test case with the raw log line it handles.

## 7. Release, deploy and store sync

- Ask Arif before bumping the version or publishing.
- Version lives in `package.json` and `server.json` (both fields). Keep them equal.
- Publishing runs from GitHub Actions (`.github/workflows/publish.yml`, `mcp-registry.yml`). Do not run `npm publish` locally unless Arif asks.
- After a publish, update the `agentsensor-mcp` row in `Web & Others/STATUS.md`.

## 8. Known gaps and hazards

- Pre-release: the MCP tool surface may still change before 1.0. Note any breaking change in the README.
- Only the Node, JavaScript and TypeScript ecosystem is supported.

## 9. Definition of done

- `npm run typecheck`, `npm run lint`, `npm test` and `npm run build` pass.
- README updated if a tool, flag or supported framework changed.
- `STATUS.md` has a session log entry.
