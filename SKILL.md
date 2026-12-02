---
name: playbook-forge
description: Turn any recurring job into a reusable playbook for ONE general agent instead of building a separate agent per task. Use when the user wants to automate or delegate a repeated task, says a task "keeps coming up", wants to build a skill/playbook/SOP for an agent, or is about to create a one-off agent for a single job. Runs a short interview, assembles a toolbox, and writes a playbook with a definition-of-done checklist the agent uses to self-check its work.
---

# Playbook Forge

One capable agent, many playbooks. Do not build a separate agent for every task —
N agents means N prompts to maintain and N things to fix. Instead, capture how a
job is done once, as a playbook the agent loads on demand.

A playbook has three parts. Build all three, in this order:

## 1. Interview

Interview the user about the job until you could do it without them. Ask in small
batches (3–4 questions at a time), and cover:

- **Trigger** — when does this job come up? What starts it?
- **Inputs** — what do you start from? Files, links, data, messages — where do they live?
- **Steps** — walk the happy path first, in order. What do you actually do?
- **Edge cases** — what goes wrong? What are the exceptions, the "watch out for"s?
- **Judgment calls** — where do you decide rather than follow a rule? What do you look at?
- **Output** — what does finished look like? Format, length, where it goes, who sees it.
- **Never** — what must the agent never do, assume, or send without asking?

Reflect the answers back as a draft playbook and let the user correct it. The
corrections are the most valuable part — they are the tacit knowledge.

## 2. Toolbox

Collect everything the job reuses, save it once, and link it from the playbook as
rules — never rebuild it per run:

- Templates (documents, messages, posts, code scaffolding)
- Reference material (style guides, examples of good output, price lists, specs)
- Scripts or commands the job runs
- Approved assets (images, logos, boilerplate)

Store the toolbox next to the playbook (a `templates/` or `toolbox/` folder) and
refer to each item by name in the playbook's steps.

## 3. Definition of Done

End every playbook with a checklist the agent runs against its own output before
handing anything back:

- [ ] Output matches the format in the playbook (structure, length, naming)
- [ ] Every fact in the output came from the inputs or the toolbox — nothing invented
- [ ] Edge cases listed in the playbook were checked, not skipped
- [ ] Anything on the "never" list was avoided or escalated to the user
- [ ] The result is placed/sent exactly where the playbook says

If an item fails, the agent fixes the output and re-checks — it does not hand back
unchecked work.

## The golden rule

**When the output is wrong, fix the playbook — don't argue in chat.** A correction
made to the playbook improves every future run; a correction made in conversation
is forgotten. After any failed or corrected run, ask: "What playbook change would
have prevented this?" and make that edit.

## Output

Produce a folder:

```
<job-name>/
  SKILL.md (or playbook.md)   <- trigger, inputs, steps, edge cases, never-list, done-checklist
  templates/                  <- the toolbox
```

Keep the playbook tight: rules and steps, not essays. If a step needs a judgment
call, write down what to look at, not just "use judgment."

## When a separate agent IS justified

Only split off a separate agent when the job genuinely needs different access,
different safety rules, or a different owner. "It's a different task" is not a
reason — that's what playbooks are for.
