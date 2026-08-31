# Magneto Claude Code plugin

Magneto is an account-companion plugin for Claude Code. It links an **existing** Magneto account over OAuth and drives computers, skills, and runs that plan already includes. This plugin never charges or subscribes; purchases stay on [https://magnetoapp.io](https://magnetoapp.io).

Do not mix rails. The plugin MCP origin is `https://mcp.magnetoapp.io/mcp` (OAuth). The keyed origin `https://magnetoapp.io/mcp` is API-key + x402 and is **not** this plugin.

## Install

Public marketplace repo lands with launch gate (#612). Until then the org is a placeholder:

```
/plugin marketplace add sensionai/magneto-claude-plugins
/plugin install magneto@magneto-plugins
```

Marketplace id is `magneto-plugins`; plugin id is `magneto` (install is `magneto@magneto-plugins`). Restart Claude Code or run `/reload-plugins` after install.

## OAuth-link flow

After enable, Claude Code talks to `https://mcp.magnetoapp.io/mcp` from this plugin's `.mcp.json`. First MCP use triggers Claude Code's native OAuth in the browser. Sign in to Magneto with an existing account. No API key, no `sk_live_*`.

## Skills

- `/magneto:discover-deploy-run` — discover marketplace skills and templates, provision a desktop on the linked plan, install an owned skill, run a computer-use job, and review results.
- `/magneto:marketplace-research` — catalog reads only (`list_skills`, `search_marketplace`, `list_templates`). Does not install, create, or run.

## Local dev

From the magneto-app repo root:

```
claude --plugin-dir ./plugins/claude/magneto
```

A `--plugin-dir` copy shadows a same-named installed plugin for the session. Validate with:

```
claude plugin validate plugins/claude/magneto
```

## Purchases

Never in-plugin. If a plan, marketplace skill, credits, or checkout is needed, link to [https://magnetoapp.io](https://magnetoapp.io) as information only — never a checkout, upgrade, or payment deep-link.
