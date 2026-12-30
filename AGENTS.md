# Agent guide: structured-event-feeds

TypeScript reader that turns ICS feeds, schema.org event pages and Luma's public discovery data into normalized events. See [`README.md`](README.md).

## Commands

- Install: `npm ci`
- Check: `npm run typecheck` and `npm test`
- MCP server (stdio): `npm run mcp`
- Live check: `npm run smoke`

## Rules

- Public repository: never commit secrets, tokens or personal data.

## Folders

- `scripts/`: Demo readers and live smoke check. These use the network.
- `src/`: ICS and JSON-LD parsers, Luma client, time handling and MCP server. This folder ships in the npm package.
- `test/`: Node tests for both parsers and the Luma client.

Each has its own `AGENTS.md`, as do their subfolders.
