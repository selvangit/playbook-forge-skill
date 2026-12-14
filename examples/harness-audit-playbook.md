# Example: Audit your agent harness before you add to it

Most agent setups grow by addition: a new instruction file, another tool,
one more always-on rule. Few grow by subtraction. This playbook runs the
subtraction pass — the same way, every time.

## Trigger
Run when an agent feels slow, inconsistent, or hard to steer — or monthly,
whichever comes first.

## Interview answers (filled once, reused every run)
- **Job:** decide, for every piece of the harness, keep / merge / delete.
- **Inputs:** instruction files, tool list, memory files, scheduled prompts.
- **Never-list:** never delete a rule that encodes a safety limit, a legal
  constraint, or a hard-won failure lesson — flag those for a human instead.

## Steps
1. Inventory: list every instruction, tool, and memory file with its size.
2. For each item ask: what breaks if this disappears for one week?
   - Nothing breaks -> delete candidate.
   - Another item already says it -> merge candidate.
   - A real failure returns -> keep, and write down which failure.
3. Apply deletions/merges in one change, so the diff is reviewable.
4. Re-run one known task before/after and compare output quality, not vibes.

## Definition of done
- [ ] Every harness item has a keep / merge / delete verdict with a reason
- [ ] Deletions applied as one reviewable diff
- [ ] One benchmark task re-run; result recorded next to the diff
- [ ] Kept rules each name the failure they prevent

## Copy-paste prompt
"Audit my agent harness. Inventory every instruction file, tool, and memory
file. For each, give a keep / merge / delete verdict and name what breaks if
it disappears for a week. Do not delete safety or hard-won failure rules —
flag those for me. Then apply the deletions as one diff and re-run [task]
before and after."
