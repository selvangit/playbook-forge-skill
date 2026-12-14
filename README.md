![GitHub stars](https://img.shields.io/github/stars/selvangit/playbook-forge-skill?style=flat) ![License: MIT](https://img.shields.io/badge/license-MIT-green)

# Playbook Forge

**Stop building a new agent for every task. Give one agent a playbook.**

Playbook Forge is a Claude skill that turns any recurring job into a reusable **playbook** — a structured file one general agent can run again and again, instead of a fragile pile of chat history or a shelf of half-finished single-task agents.

## Why playbooks beat more agents

Separate agents per task means separate prompts to maintain, and most of them end up half-finished. Teams learned this long ago with people: you don't hire a new person for every job — you give one good person a playbook. Playbook Forge builds that playbook with you, in three parts:

1. **Interview** — the agent asks how the work is actually done (trigger, inputs, steps, edge cases, judgment calls, output format, the never-list) and reflects it back for correction before writing anything.
2. **Toolbox** — the templates, scripts, docs, and examples the job needs, saved once and linked into the playbook as rules, so nothing is rebuilt per run.
3. **Definition of Done** — a checklist inside the playbook so the agent self-checks its output before handing it back.

**Golden rule:** when the output is wrong, *fix the playbook, not the chat* — one edit improves every future run.

## See it

Before: "research X overnight" re-explained in chat every time, results
uncheckable. After: one playbook file — interview answers, toolbox,
definition of done — the agent runs the same way every time.
See the full worked example: [a playbook for a long-running agent](examples/long-running-agent-playbook.md).

Second worked example: [audit your agent harness before you add to it](examples/harness-audit-playbook.md) — keep / merge / delete, with a definition of done.

## Install

Copy this folder into your Claude skills directory:

```bash
git clone https://github.com/selvangit/playbook-forge-skill.git
cp -r playbook-forge-skill ~/.claude/skills/playbook-forge
```

Then ask Claude: *"Use Playbook Forge to turn this job into a playbook"* and describe the recurring work. The full method lives in `SKILL.md`; starter templates are in `templates/`.

## Who it's for

- Anyone running the same multi-step job through an AI agent more than twice
- Builders who keep re-explaining the same workflow in new chats
- Teams standardizing how agents do recurring work

## More by Selvan

- [TokenWise](https://github.com/selvangit/tokenwise) — get more real work out of every Claude usage limit
- [Trip Value Planner](https://github.com/selvangit/trip-value-planner-skill) — plan trips on total value, not headline price
- [Claude Trader Swarm](https://github.com/selvangit/claude-trader-swarm) — an evolution harness for paper-trading strategy agents
- Writing: [Selvan on AI](https://selvan1p.substack.com) — a daily AI newsletter

## License

MIT
