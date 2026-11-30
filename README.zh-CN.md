# anyfile skills

[English](README.md) · 简体中文

[anyfile-cli](https://www.npmjs.com/package/anyfile-cli) 的 Agent Skill。`anyfile` Skill 教能执行命令行的 Agent（Claude Code、Codex、Cursor、Gemini CLI 等）读取普通文本工具读不了的本地文件：PDF、Office、SQLite/DuckDB、Outlook PST、Apple plist、HDF5、SPSS、EPUB、压缩包、PSD/EXR/HEIC/RAW、DWG/DXF/IFC/STEP、3D 模型等。Skill 通过 `anyfile` CLI 先识别文件，再提取结构化文本、执行只读 SQL 或渲染 PNG 预览。全部在本机运行，文件不会上传。

需要 Node.js 24+。Agent 通过 `npx -y anyfile-cli` 调用 CLI，也可以用 `npm i -g anyfile-cli` 安装。

## 安装

所有 [skills CLI](https://github.com/vercel-labs/skills) 支持的 Agent：

```bash
npx skills add tianzhipeng-git/anyfile-skills
```

Claude Code 插件市场：

```text
/plugin marketplace add tianzhipeng-git/anyfile-skills
/plugin install anyfile@anyfile-skills
```

## 改用 MCP

不能执行命令行的客户端（Claude Desktop、聊天应用等）请改用同一 npm 包提供的 MCP 服务，不需要安装 Skill：

```json
{ "mcpServers": { "anyfile": { "command": "npx", "args": ["-y", "anyfile-cli", "mcp", "--allow-dir", "/abs/path/to/files"] } } }
```

完整说明：[anyfile.top/zh-CN/agent](https://www.anyfile.top/zh-CN/agent)

## 贡献

`skills/` 从 [anyfile-viewer](https://github.com/tianzhipeng-git/anyfile-viewer/tree/main/skills) 同步而来，Skill 与 CLI 在那里一起维护。问题与 PR 请提交到该仓库。
