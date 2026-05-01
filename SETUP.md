# Setup Guide

## Prerequisites

- [Node.js](https://nodejs.org/) v20+
- [n8n](https://n8n.io/) running locally at `http://localhost:5678`
- [Claude Code](https://claude.ai/code) CLI or VS Code extension

## 1. Configure n8n-mcp

Copy the example env file and fill in your n8n API key:

```bash
cp n8n-mcp/.env.example n8n-mcp/.env
```

Edit `n8n-mcp/.env` and set:

```env
N8N_API_URL=http://localhost:5678
N8N_API_KEY=<your key>           # n8n Settings → API → Create API Key
MCP_MODE=stdio
WEBHOOK_SECURITY_MODE=moderate
```

## 2. Build n8n-mcp

```bash
cd n8n-mcp
npm install
npm run build
```

The server entry point is `n8n-mcp/start-mcp.js`. The `.mcp.json` in the project root already points to it.

## 3. Verify the MCP connection

Open Claude Code in this directory and run `/mcp`. The `n8n` server should show green. If it shows **Failed**, run:

```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}' | node n8n-mcp/start-mcp.js
```

A JSON response means the server is working — reload the MCP connection in Claude Code.

## 4. Install n8n-skills (optional but recommended)

n8n-skills are already included in `n8n-skills/`. They activate automatically in Claude Code when you ask workflow-related questions.

To update them:

```bash
cd n8n-skills
git pull
```

## Structure

```
n8n_workflows/
├── .mcp.json          # MCP server config — points to n8n-mcp/start-mcp.js
├── .claude/           # Claude Code project settings
├── CLAUDE.md          # Claude instructions for this project
├── SETUP.md           # this file
├── n8n-mcp/           # MCP server source (v2.49.0)
│   ├── .env           # your local config (git-ignored)
│   └── start-mcp.js  # server entry point
└── n8n-skills/        # 7 Claude Code skills for n8n workflow building
```
