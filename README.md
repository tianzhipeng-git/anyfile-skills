# anyfile skills

English · [简体中文](README.zh-CN.md)

Agent Skills for [anyfile-cli](https://www.npmjs.com/package/anyfile-cli). The `anyfile` skill teaches agents with a shell (Claude Code, Codex, Cursor, Gemini CLI, …) to read local files that plain text tools cannot: PDF, Office, SQLite/DuckDB, Outlook PST, Apple plist, HDF5, SPSS, EPUB, archives, PSD/EXR/HEIC/RAW, DWG/DXF/IFC/STEP, 3D models, and many more. The skill uses the `anyfile` CLI to inspect the file, then extract structured text, run read-only SQL, or render a PNG preview. Everything runs locally; files are never uploaded.

Requires Node.js 24+. The agent runs the CLI through `npx -y anyfile-cli`, or you can install it with `npm i -g anyfile-cli`.

## Install

Any agent supported by the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add tianzhipeng-git/anyfile-skills
```

Claude Code plugin marketplace:

```text
/plugin marketplace add tianzhipeng-git/anyfile-skills
/plugin install anyfile@anyfile-skills
```

## MCP instead

For clients without a shell (Claude Desktop, chat apps), use the MCP server from the same npm package instead of the skill:

```json
{ "mcpServers": { "anyfile": { "command": "npx", "args": ["-y", "anyfile-cli", "mcp", "--allow-dir", "/abs/path/to/files"] } } }
```

Full guide: [anyfile.top/en/agent](https://www.anyfile.top/en/agent)

## Contributing

`skills/` is mirrored from [anyfile-viewer](https://github.com/tianzhipeng-git/anyfile-viewer/tree/main/skills), which ships the skill together with the CLI. Please open issues and pull requests there.
