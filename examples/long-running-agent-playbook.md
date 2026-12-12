# Worked example: a playbook for a long-running agent

A persistent agent given a deadline instead of a question is only as good as
its brief. This is a complete Playbook Forge playbook for one recurring job —
"overnight research pass" — showing the three parts filled in for real.

## The job in one line
Given a topic and a time budget, produce a cited brief by morning — or stop
early and say why.

## Interview answers (how the work is actually done)
- Trigger: a topic + deadline ("brief me on X by 7 AM").
- Inputs: the question, the decision it feeds, sources already trusted.
- Steps: scope → gather → cross-check claims → draft → self-review against sources.
- Judgment calls: when two sources disagree, report both; never average them.
- Output: one brief, claims cited, unknowns listed separately from findings.
- Never-list: never invent a citation; never spend past the time budget;
  never send/publish anything — the brief waits for a human.

## Toolbox
- Source log template (claim | source | quote | confidence).
- Checkpoint file: every hour, append what is done, what is next, what is stuck.
  If the run dies, the next run resumes from the checkpoint, not from zero.

## Definition of Done
- [ ] Every factual claim has a source in the log
- [ ] Disagreements between sources are shown, not smoothed over
- [ ] Unknowns are listed as unknowns
- [ ] Checkpoint file shows the final state and total time spent
- [ ] Stopping condition honored: deadline hit, budget hit, or brief complete —
      whichever came first, stated in the first line of the brief

## The rule that makes it safe to leave running
Checkpoints + a never-list + a stopping condition. An agent that can show its
work hourly and knows when to stop can be trusted with a deadline; one that
cannot should only ever get a question.

More worked AI patterns, daily: https://selvan1p.substack.com
