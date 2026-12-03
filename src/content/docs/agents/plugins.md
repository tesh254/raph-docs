---
title: Plugins
description: Connect Raph to coding agents and Herdr.
---

Install the Raph CLI first and ensure `raph` is on the host's PATH. The plugin
MCP server runs `raph start` and uses the same local data as the CLI and Studio.

## Claude Code

Raph's repository contains a Claude Code marketplace and plugin. In Claude Code:

```text
/plugin marketplace add tesh254/raph
/plugin install raph@raph
```

The plugin includes the Raph skill and MCP server. If you already configured a
separate Raph MCP server, disable one of the two entries to avoid duplicate
connections. For manual MCP setup, use `raph agents mcp setup --scope global`
or `--scope local --path /path/to/project`.

## OpenCode

`raph agents mcp setup --scope global` installs the Raph MCP entry and an
OpenCode **v2** plugin in the user configuration directory. Use `--scope local
--path /path/to/project` for a project. The plugin provides a `raph_workflow`
tool; Raph's MCP server supplies the memory and handoff operations.

OpenCode v1 uses a different plugin API. The v2 plugin is not compatible with
v1; use the MCP entry without the plugin on v1. Setup upgrades the exact prior
Raph plugin, but refuses to overwrite a locally modified file. Move or back up
that file and retry if you want the packaged version. Use `--dry-run` to preview
setup. To remove it, remove the Raph MCP entry and the Raph plugin file from the
scope you installed; leave other entries intact.

## Codex

The Raph source repository contains `.agents/plugins/marketplace.json` and
`plugins/raph`, a local-marketplace package with the Raph skill and MCP server.
With a local checkout and a Codex CLI that supports plugins, register and install it:

```sh
codex plugin marketplace add /path/to/raph
codex plugin add raph@personal
```

Use `codex plugin list` to check discovery and `codex plugin remove raph@personal`
to remove the installed plugin. Open the repository as a trusted project for
project configuration. See [OpenAI's local marketplace instructions](https://developers.openai.com/plugins/build/plugins)
for desktop and personal marketplace setup without the CLI. Desktop plugin-page
discovery depends on the client version and has not yet been verified here.

For direct MCP setup, `raph agents mcp setup --scope global` writes the Raph
entry in `~/.codex/config.toml`; `--scope local --path /path/to/project` uses
the project config. Setup writes the config even when the Codex CLI is absent,
so a desktop installation can use the direct connection. Avoid enabling both a
direct Raph MCP entry and the plugin's MCP server at the same time.

## Herdr

Run `raph herdr setup --dry-run` to preview and `raph herdr setup` to install or
update the bundled Herdr mod in your current layout. The command preserves other
mods and layout nodes and refuses to overwrite modified Raph files. A built-in
Herdr layout is cloned first, so Herdr must be running for that case. Set
`HERDR_APP_HOME` to use a different Herdr home.

The `□ Raph` button opens a panel for the active space's machine. Search, create, edit, and
deprecate project, shared, or global memories; manage project or global
handoffs; send a saved item to an idle agent in the same space; and inspect or
manage synchronized repositories. The mod README explains installation,
confirmation for destructive actions, and the operations it does not expose.

## Other agents

Run `raph agents mcp setup --path . --dry-run` to preview configuration changes.
Use `--scope global` or `--scope local` explicitly to choose the intended scope.
