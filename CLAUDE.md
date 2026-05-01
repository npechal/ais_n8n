# CLAUDE.md

This project is an n8n workflow library for an AI agency. The goal is to build, debug, and optimize production-grade n8n automations using the n8n-mcp MCP server and n8n-skills.

## Environment

- **n8n instance**: `http://localhost:5678`
- **MCP server**: `n8n-mcp` v2.49.0 — available as the `n8n` MCP server (see `.mcp.json`)
- **n8n-skills**: `./n8n-skills/` — 7 Claude Code skills for expert workflow building

## How to Work Here

### Use n8n-skills for every workflow task

Invoke skills via `/n8n-skills` or by name. They provide expert guidance that complements the MCP tools:

| Task | Skill to use |
|---|---|
| Find the right node | `n8n-mcp-tools-expert` |
| Configure a node | `n8n-node-configuration` |
| Write expressions | `n8n-expression-syntax` |
| Design workflow structure | `n8n-workflow-patterns` |
| Fix validation errors | `n8n-validation-expert` |
| Write Code node JS | `n8n-code-javascript` |
| Write Code node Python | `n8n-code-python` |

### Looking up node documentation

Use `get_node` with `mode=docs` to read the full official n8n documentation for any node directly — no browser needed. This covers parameters, filters, events, output structure, credentials required, and common issues.

```
get_node(nodeType="nodes-base.gmailTrigger", mode="docs", detail="full")
```

Always consult node docs before configuring unfamiliar nodes rather than guessing parameters.

### Standard build workflow

1. `search_nodes` → find the right nodes
2. `get_node` → get config details (use `standard` detail level)
3. `n8n_create_workflow` or `n8n_update_partial_workflow` → build/update
4. `n8n_validate_workflow` → validate before testing
5. `n8n_autofix_workflow` → fix common issues automatically
6. `n8n_test_workflow` → run a test execution

### Prefer partial updates over full rewrites

Always use `n8n_update_partial_workflow` for edits — it's the most-used tool (99% success rate) and uses far fewer tokens than full workflow replacement. Only use `n8n_update_full_workflow` when restructuring the entire workflow.

### Debugging

- `n8n_executions` — inspect recent execution results and errors
- `n8n_validate_workflow` — catch structural issues before running
- `n8n_audit_instance` — security audit (hardcoded secrets, unauthenticated webhooks, etc.)
- Check `n8n_health_check` first if MCP tools are unresponsive

### Templates

Use `search_templates` (modes: `keyword`, `by_nodes`, `by_task`) to find existing patterns before building from scratch. Deploy with `n8n_deploy_template`.

## Key Conventions

- Webhook data lives under `$json.body`, not `$json` directly
- Use `{{ }}` for all n8n expressions
- Validate every workflow before activating — do not skip this step
- When credentials are needed, use `n8n_manage_credentials` with `getSchema` first to know required fields

## Project Structure

```
n8n_workflows/
├── CLAUDE.md          # this file
├── .mcp.json          # MCP server config (n8n-mcp stdio)
├── n8n-mcp/           # n8n-mcp server source (v2.49.0)
└── n8n-skills/        # Claude Code skills for n8n workflow building
```
