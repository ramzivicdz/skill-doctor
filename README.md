![Skill Doctor](assets/banner.png)

# Skill Doctor 🩺

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[Français](README.fr.md) · [العربية](README.ar.md)

**Before you install that skill pack, plugin or MCP server: what is
really inside, what will it cost your quota every conversation, and is
any of it dangerous? Skill Doctor reads it first and tells you in plain
words — then installs only the parts your projects actually use.**

Works with any agent tool (Claude Code, Antigravity, Cursor, Codex,
Windsurf, Copilot…) and any pack: GitHub skills, plugin bundles, MCP
servers, connectors.

## The problem

A skill pack is not free just because it is open source:

- Its descriptions load into **every conversation** and eat quota
  before you type a word
- Whole packs ship hundreds of skills for stacks you do not use
- Scripts inside can call the network, delete files, or ask for keys
- Duplicates and overlaps silently push out the skills you need
- Stars and a pretty README prove nothing about any of that

## What Skill Doctor does

1. **Audit first, read-only** — source, licence, last commit, Issues,
   real contents vs claims. Nothing installed, nothing run.
2. **Quota cost with numbers** — how many skills/tools, description
   weight per conversation (honest estimate), duplicates, budget risk.
3. **Risk in plain words** — every script read and explained, network
   calls, deletions, permissions, keys and hidden paid tiers named.
4. **Verdict card** — INSTALL À LA CARTE / INSTALL ALL / WAIT /
   DO NOT INSTALL, scored /10, useful vs useless skills by name.
5. **Install à la carte** — only what serves your current projects.
   The rest stays out, listed, reversible. **Nothing is deleted.**
6. **Verify** — before/after counts, one real test per installed skill.

![How it works](assets/how-it-works.png)

## Is it safe? What it does NOT do

Skill Doctor is plain Markdown rules and prompts — no executable, no
installer, no account, no API key, nothing sent anywhere. It never runs
an install script it has not read, and it never asks for your keys in
chat. If a pack needs a key, it tells you which one and where you paste
it in the tool itself.

## Install

### Easiest: download the zip (no code)

1. Go to **Releases → Latest**
2. In **Assets**, download `skill-doctor.zip` (not the source code zip)
3. Unzip, then copy the `skill-doctor/` folder as below for your tool

### Or let your AI install it

Give your agent this repository link and say: *"Install this skill for
me: read the README first, explain what you will copy where, then
install it. Audit read-only first, delete nothing."*

### Claude Code
Copy `skill-doctor/` into `~/.claude/skills/`, then ask:
*"Use skill-doctor: audit this pack before I install it: <link>"*

### Antigravity
Copy the folder into your global skills (`~/.gemini/skills/`), or paste
the audit prompt from `references/audit-prompts.md`.

### Cursor / Codex / other agents
Paste the generic audit prompt from `references/audit-prompts.md`, then
install the rules from `templates/` into your global instructions.

## Files

- `SKILL.md` — the skill: full audit map, verdict card, workflow
- `references/audit-prompts.md` — copy-paste audits per tool family
- `references/checklist.md` — one-page before-you-install checklist
- `templates/verdict-card.md` — the report template
- `templates/install-a-la-carte-rule.md` — permanent install discipline
- `examples/` — a filled verdict card, so you see the output first

## Companion

[Quota Saver](https://github.com/ramzivicdz/quota-saver) — audit and
cut your agent's token/quota consumption. Skill Doctor checks packs
before they get in; Quota Saver cleans what is already inside.

## License

MIT — use it, fork it, share it, even in commercial projects (keep the
license notice; no warranty). If it saves you from a bad pack, star
the repo ⭐ and share the verdict card in an Issue.
