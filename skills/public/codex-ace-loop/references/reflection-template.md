## Reflection Template (Codex ACE Loop)

Use this after an iteration to turn execution evidence into atomic skills.

### Inputs to collect

- Task goal for this iteration (1 sentence)
- What changed (files + intent)
- What verification ran (commands)
- What happened (pass/fail + key error snippets)

### Output (fill these)

1. Outcome: `succeeded` / `failed` / `partial`
2. Evidence: 1–3 concrete facts (error string, failing test name, metric)
3. Root cause (if failed): the first wrong assumption or broken constraint
4. Correct approach: the smallest change likely to fix the root cause
5. Learnings (1–5 items): each must be
   - imperative command
   - one concept
   - specific (avoid “be careful”)
   - backed by evidence

### Tagging existing skills

- Tag a previously-used skill as `helpful` if it clearly contributed to success.
- Tag as `neutral` if it was reasonable but not decisive.
- Tag as `harmful` if it pushed the iteration toward a wrong choice.

