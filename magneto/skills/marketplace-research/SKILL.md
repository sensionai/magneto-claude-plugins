---
description: >-
  Use when the user only wants to browse or compare Magneto marketplace skills
  and computer templates, without deploying a computer or installing anything.
  Do not use to purchase, subscribe, install, create, or run.
---

# Marketplace research

This skill runs in Claude Code against the Magneto plugin MCP (OAuth account companion).

Catalog-read research only. Use this when the user wants to browse or compare marketplace skills and computer templates, not to change their account.

## Refusals

Never attempt to purchase, subscribe, or upgrade inside this plugin. Never emit a checkout, upgrade, or payment deep-link. If the user wants a plan, a marketplace skill purchase, credits, or checkout, describe the option and link to https://magnetoapp.io. Do not call `install_skill`, `create`, or `run`.

## Expected inputs

A research question (find skills, compare templates, list what is in the catalog). Optional search query or category. No computer id is required.

## Step sequence

1. Call `list_skills` and/or `search_marketplace` to browse marketplace skills.
2. Call `list_templates` to browse computer templates.
3. Summarize catalog results: names, ids, short descriptions, and whether a skill appears owned or free. Never invent prices as a buy call to action.

Expected output: a comparison or shortlist grounded in tool results only.

## What not to invent

Do not invent skill ids, template ids, prices, or ownership. Do not call `bash`, `action`, `screenshot`, `gateway_url`, `chat`, or any payment tool — they are not on this surface.

## When to stop

After summarizing catalog reads. If the user then asks to deploy, install, or run, stop this skill and do not start those tools from here — point them at https://magnetoapp.io for purchases, or at `/magneto:discover-deploy-run` for account-owned actions. If a catalog call returns a plan or entitlement 403 with informational copy, name the state, link https://magnetoapp.io, and do not emit an upgrade call to action.
