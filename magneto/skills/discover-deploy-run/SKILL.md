---
description: >-
  Use when the user wants to discover Magneto templates or marketplace skills,
  provision or start a computer on their existing Magneto account, install a
  skill the account already owns, run a computer-use instruction, and review
  the run. Do not use to purchase, subscribe, upgrade, check out, or mint
  gateway credentials. Do not use for bash, raw GUI actions, or screenshots.
---

# Discover → deploy → run → review

This skill runs in Claude Code against the Magneto plugin MCP (OAuth account companion).

Magneto is an account companion. This skill sequences catalog discovery, computer inventory, provision and lifecycle, owned-only install, a computer-use run, and review.

## Refusals

Never attempt to purchase, subscribe, or upgrade inside this plugin. Never emit a checkout, upgrade, or payment deep-link. If the user wants a plan, a marketplace skill purchase, credits, or checkout, describe the option and link to https://magnetoapp.io. Runs and computer lifecycle bill the linked account's existing plan. If `install_skill` is refused because the skill is unowned or paid, stop and point at https://magnetoapp.io — do not retry, do not look for a purchase tool.

## Expected inputs

A user goal in the discover / deploy / run / review loop. Optional `computer_id`, `skill_id`, template id, and a run instruction. Call `get` before a write when the computer id is uncertain. Do not invent ids, ownership, or plan state.

## Step sequence

### 1. Discover

Call `list_templates` and/or `search_marketplace` and/or `list_skills` to show catalog options that match the goal. Summarize names, ids, and whether a skill is already owned. Never invent prices as a buy call to action.

Expected output: a short catalog summary with ids the user (or later steps) can reuse.

### 2. Inventory

Call `list` to see the linked account's computers. Call `get` for the computer the user means to use when the id is uncertain or before any write.

Expected output: computer ids, names, and states. Use only ids returned by `list` or `get`.

### 3. Deploy

Call `create` if the user needs a new computer on their existing plan. Use lifecycle tools as requested: `start`, `stop`, `restart`, `resize`. Call `delete` only when the user clearly asks to deprovision.

Expected output: the resulting computer id and state. If the plan does not cover the action, stop (see When to stop).

### 4. Install

Call `install_skill` only for a skill the account already owns, or a free/uploader skill the surface will accept. If the skill is unowned or paid, refuse: do not retry `install_skill`, do not look for a purchase tool, and point at https://magnetoapp.io.

Expected output: installed skill id on that computer, or a refusal plus the informational link.

### 5. Run

Call `run` with the user's instruction on the chosen computer.

Expected output: a run id from the tool result.

### 6. Review

Call `list_runs` and/or `get_run` to report status and outcome. Call `stop_run` if the user asks to stop.

Expected output: run state and any instruction/result text the tools return.

## What not to invent

Do not invent computer ids, run ids, ownership, or plan state. Do not call `bash`, `action`, `screenshot`, `gateway_url`, `chat`, or any payment tool — they are not on this surface. Do not mint gateway credentials.

## When to stop

If a plan or entitlement check returns 403 with informational copy, name the state, link https://magnetoapp.io, and do not emit an upgrade call to action. If `install_skill` is refused for an unowned or paid skill, stop the same way.
