# Playbook Forge

A Claude skill that turns any recurring job into a reusable **playbook** for one
general agent — instead of building a separate agent for every task.

## Why

Separate agents per task means separate prompts to maintain, and most of them end
up half-finished. Teams learned this long ago with people: you don't hire a new
person for every job, you give one good person a playbook. Playbook Forge builds
that playbook with you:

1. **Interview** — the agent asks how the work is done (trigger, inputs, steps,
   edge cases, judgment calls, output, never-list) and reflects it back for
   correction.
2. **Toolbox** — templates, scripts, docs, and examples saved once and linked to
   the playbook as rules, so nothing is rebuilt per run.
3. **Definition of Done** — a checklist inside the playbook so the agent
   self-checks its output before handing it back.

Golden rule: when output is wrong, **fix the playbook, not the chat** — one edit
improves every future run.

## Install

Copy the `playbook_forge` folder into your Claude skills directory, or install it
as part of a skills collection. The skill triggers when you ask to automate,
delegate, or document a recurring task, or when you're about to build a one-off
agent for a single job.

## Contents

- `SKILL.md` — the skill itself
- `templates/playbook-template.md` — the playbook skeleton
- `templates/interview-prompts.md` — copy-paste questions to extract a job into a playbook

## License

MIT — see `LICENSE`.
