# AGENTS.md

Guidance for OpenCode, Claude Code, and other AI coding agents working in `hana-cli-claude-plugin`.

## Overview

This repository is the standalone **Claude Code plugin** (`SAP-samples/hana-cli-claude-plugin`) that registers the `hana-cli` MCP server (`npx -y -p hana-cli hana-cli-mcp`).

## Related Ecosystem Repositories

| Repository | Local Sibling Path | Purpose |
|---|---|---|
| [`SAP-samples/hana-developer-cli-tool-example`](https://github.com/SAP-samples/hana-developer-cli-tool-example) | `../hana-developer-cli-tool-example` | Primary `hana-cli` CLI + TypeScript MCP server (`mcp-server/`). Also contains `plugin/`, which mirrors this repository. |
| [`SAP-samples/hana-cli-claude-plugin`](https://github.com/SAP-samples/hana-cli-claude-plugin) | `.` (this repo) | Standalone Claude Code plugin (`.claude-plugin/plugin.json` + `.mcp.json`). |
| [`SAP-samples/hana-cli-vscode-mcp`](https://github.com/SAP-samples/hana-cli-vscode-mcp) | `../hana-cli-vscode-mcp` | VS Code Marketplace MCP extension (`SAPOSS.hana-cli-mcp`). |

## Rules & Sync Points

1. **Mirror Sync**: Any changes to `.mcp.json` or `.claude-plugin/plugin.json` here should be kept in sync with `../hana-developer-cli-tool-example/plugin/`.
2. **MCP Server Implementation**: All MCP tools, resources, prompts, and the tiered tool architecture (`hana_execute`, `hana_discover_by_category`, Tier-1 tools) live in `../hana-developer-cli-tool-example/mcp-server/src/`.
3. **REUSE Compliance**: Maintain REUSE license metadata in `REUSE.toml`.
