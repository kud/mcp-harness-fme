<div align="center">

<img src="assets/icon.svg" width="128" alt="Harness FME MCP icon" />

# Harness FME MCP

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![npm](https://img.shields.io/npm/v/@kud/mcp-harness-fme?style=flat-square&color=CB3837)
![MIT](https://img.shields.io/badge/licence-MIT-22C55E?style=flat-square)

**MCP server for Harness FME (Split.io) — read and toggle feature flags.**

<a href="https://kud.io/projects/mcp-harness-fme">Website</a> · <a href="https://kud.io/projects/mcp-harness-fme/docs">Documentation</a>

</div>

## Features

- **40 tools** — workspaces, environments, feature flags and their definitions, classic and rule-based segments, and change requests
- **One flag, every environment** — `compare_flag_environments` reads them all in one call and lists the fields that differ; `get_flag_history` shows what changed and when, for changes made through an approval flow
- **Kill and restore** — kill a flag to send all traffic to its default treatment, and bring it back with one more call
- **A guard on destructive calls** — every delete, kill, archive and disable needs `confirm: true`
- **Readable by default** — times come with an ISO 8601 twin, owners with their names, and you can pass workspaces and environments by name or ID
- **Approval flows** — submit a rule-based segment change as a request, with approvers if you need them

## Install

There's nothing to install: your MCP client runs the server with `npx`. You need Node.js 20 or later and a [Harness FME API key](https://kud.io/projects/mcp-harness-fme/docs). To check that it starts:

```sh
MCP_HARNESS_FME_API_KEY=your_api_key npx --yes @kud/mcp-harness-fme@latest
```

## Usage

Ask in plain words, and your assistant picks the tool:

```console
> Is new-checkout set up the same way in Staging and Production?

compare_flag_environments  workspace: Shop  flag: new-checkout
  Not quite. Both default to "off", but Staging lets all its traffic
  into the rules and Production only 20%.
```

## Configuration

It works with any MCP-compatible client: Claude Desktop, Cursor, Cline, Zed, Continue and others. Register it in your client's MCP configuration:

```json
{
  "mcpServers": {
    "harness-fme": {
      "command": "npx",
      "args": ["--yes", "@kud/mcp-harness-fme@latest"],
      "env": {
        "MCP_HARNESS_FME_API_KEY": "your_api_key"
      }
    }
  }
}
```

Where the file lives depends on the client; Claude Desktop, for example, uses `claude_desktop_config.json` (Settings → Developer → Edit Config). Claude Code has a shortcut:

```sh
claude mcp add --transport stdio --scope user harness-fme \
  --env MCP_HARNESS_FME_API_KEY=your_api_key \
  -- npx --yes @kud/mcp-harness-fme@latest
```

The server stops at startup if the key is missing. `get_flag_url`, which links to a flag in the web UI, needs [two more variables](https://kud.io/projects/mcp-harness-fme/docs/tools-flags); every other tool works without them.

The tools, with their arguments, are in the documentation: [flags](https://kud.io/projects/mcp-harness-fme/docs/tools-flags), [segments](https://kud.io/projects/mcp-harness-fme/docs/tools-segments), [workspaces and environments](https://kud.io/projects/mcp-harness-fme/docs/tools-workspaces-environments).

<!-- landing:skip -->

## Development

```sh
git clone https://github.com/kud/mcp-harness-fme.git
cd mcp-harness-fme
npm install
npm run dev           # run from source with tsx
npm run inspect:dev   # open the MCP Inspector against the source
npm test              # run the Vitest suite
npm run build         # compile to dist/
```

Tools are registered in `src/index.ts`; their handlers live in `src/tools.ts` and call [`@kud/harness-fme`](https://www.npmjs.com/package/@kud/harness-fme), the client library this server shares with the terminal tool [`@kud/harness-fme-cli`](https://www.npmjs.com/package/@kud/harness-fme-cli).

<!-- landing:/skip -->

📚 **Full documentation → [mcp-harness-fme/docs](https://kud.io/projects/mcp-harness-fme/docs)**
