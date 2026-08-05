# POC Eval — presales team skills marketplace

Claude Code skills for our presales/POC team, distributed as a plugin marketplace
so everyone gets updates centrally instead of copy-pasting files around.

## Install (one-time, per person)

In Claude Code, run:

```
/plugin marketplace add https://github.com/JEDI455/POC_eval
/plugin install value-critique@poc-eval-skills
```

## Use

```
/value-critique:value-critique
```

Run it inside a POC/demo repo. It reads the codebase, infers the value pitch
you're implicitly making to the client, and fires back skeptical, industry-aware
questions — no fixes, just critique and leading questions to bring to the client
meeting.

## Getting updates

When a skill in this repo is updated (version bump in its `plugin.json`), pull
the update with:

```
/plugin marketplace update poc-eval-skills
```

## Adding a new skill to this marketplace

1. Create `plugins/<skill-name>/.claude-plugin/plugin.json` and
   `plugins/<skill-name>/skills/<skill-name>/SKILL.md`.
2. Add an entry for it under `plugins` in `.claude-plugin/marketplace.json`.
3. Bump versions and push.
