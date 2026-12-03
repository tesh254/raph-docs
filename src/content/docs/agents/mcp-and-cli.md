---
title: MCP & CLI
description: Two equivalent ways for agents to use raph.
---

raph exposes the same capabilities two ways. **Prefer MCP** when it is
connected; fall back to the CLI otherwise.

## MCP server

Start the server (stdio):

```bash
raph start
```

For stateless Streamable HTTP, run `raph start --http-port 4546` and connect
to `http://127.0.0.1:4546/mcp`. The endpoint binds only to IPv4 loopback and
rejects browser Origin headers and untrusted Host headers. It has no
authentication; local processes can call its tools. Stop it with Ctrl-C.
HTTP request bodies, including the JSON-RPC envelope, are limited to 1 MiB.
Use stdio for larger requests.
Stateless requests do not make the Raph database temporary. Automatic agent
setup continues to configure stdio.

The Lebro MCP server emits JSON text with structured results, and reports
generic tool errors instead of the previous detailed handler errors. Update
clients that depend on the old formatting or error text. Building the CLI from
source requires Go 1.26 or later.

Install project config for supported agents automatically:

```bash
raph agents mcp setup --path .
```

This writes the correct config for OpenCode (`opencode.json`), Claude Code
(`.mcp.json`), Codex (`.codex/config.toml`), Cursor (`.cursor/mcp.json`), and Pi
(`.pi/mcp.json`). Add `--dry-run` first to preview target files before writing.

### Tools

- `learn_raph` — server workflow and tool orientation
- `search` — graph search with CLI-friendly modes (auto/literal/Go regexp/vector, type & scope filters)
- `hybrid_semantic_search`, `multi_query_search`
- `search_codebase`, `index_codebase`
- `store_memory`, `update_memory`, `deprecate_memory`, `get_memory_history`
- `search_project_knowledge`, `search_shared_knowledge`, `search_global_preferences`
- `store_rule`, `list_rules`
- `add_document`, `list_documents`, `read_document`, `update_document`, `delete_document`, `link_nodes`
- `crawl_url`, `crawl_website`
- `graph_neighbors`, `graph_neighbors_cross_corpus`, `best_vector_match`

## CLI for agents

Every command takes `--format json|text`. raph defaults to JSON when it detects
it is being called by an agent (via the `RAPH_FORMAT`/`RAPH_JSON` env or a
non-terminal stdout), and to text in an interactive terminal. So an agent can
just run:

```bash
raph search "auth middleware" --type func
raph mem search "deployment" --scope project
raph rules list --all
raph doc list --type handoff
```

and parse the JSON, with no flags required. Humans get readable output
automatically.
