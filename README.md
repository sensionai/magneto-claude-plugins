# Magneto Claude Code marketplace

Git-hosted marketplace for the Magneto Claude Code plugin. Marketplace id is `magneto-plugins`; it currently lists one plugin, `magneto`.

`magneto` is an account companion: it OAuth-links an existing Magneto account and drives computers, skills, and runs that account already includes. It never charges or subscribes.

## Install

Public marketplace repo lands with launch gate (#612). Until then the org is a placeholder:

```
/plugin marketplace add sensionai/magneto-claude-plugins
/plugin install magneto@magneto-plugins
```

## Local (in-repo) add

From this worktree, before the public repo exists:

```
/plugin marketplace add ./plugins/claude
/plugin install magneto@magneto-plugins
```

Then restart Claude Code or `/reload-plugins`.

## Docs and rails

Docs: https://magnetoapp.io/developers/claude

Plugin MCP origin is `https://mcp.magnetoapp.io/mcp` (OAuth). The keyed origin `https://magnetoapp.io/mcp` is **not** this plugin.

Skills, OAuth, and usage live in the plugin README (`magneto/README.md`) and the docs page.
