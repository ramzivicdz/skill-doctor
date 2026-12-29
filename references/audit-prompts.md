# Audit prompts — copy, paste, fill the link

## Generic (any agent)

```text
Use skill-doctor. Audit this pack BEFORE installing anything, read-only:
<LINK OR FOLDER>

Do not run any install script. Report the verdict card:
source and licence, last commit, how many skills/tools/scripts inside,
description weight loaded every conversation (estimate, labelled),
which skills serve my current projects by name, which are useless,
duplicates of what I already have, every script explained in plain
words (network calls, deletions, permissions, keys, paid tiers),
and your verdict: INSTALL À LA CARTE / INSTALL ALL / WAIT /
DO NOT INSTALL, scored /10. Wait for my go before installing.
```

## Claude Code

```text
Use skill-doctor: audit <LINK> read-only before I install it.
Check it against my current skills in ~/.claude/skills and skills-off:
duplicates, description weight, customization budget risk.
Verdict card first, install nothing without my go.
```

## Antigravity

```text
Use skill-doctor: audit <LINK> read-only before I install it.
Check it against my active plugins, MCP servers and customization
budget: what it adds, what it duplicates, what it would push out.
Verdict card first, install nothing without my go.
```

## Re-audit an update

```text
Use skill-doctor: this pack updated to <VERSION>. Diff it against the
version I run: new skills, changed scripts, new permissions, new keys
or paid tiers, description weight change. Verdict card, update nothing
without my go.
```

## After install — verification

```text
Use skill-doctor: verify the install. Active skills/tools before and
after, description weight, budget warnings, one real test task per
installed skill, and where the parts we left out are shelved.
```
