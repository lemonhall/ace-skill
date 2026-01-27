---
name: codex-ace-loop
description: Iterative Run→Reflect→Learn loop for long or complex Codex coding tasks with persistent skillbook injection, git-based stall detection, and commit-after-edit discipline. Use when the user wants the agent to keep iterating until done, learn from execution feedback, or run an autonomous multi-iteration coding session.
---

# Codex Ace Loop

## Overview

Run a tight iteration loop: execute a small chunk, verify, reflect into atomic skills, inject them into the next iteration, and stop on stall.

## Files

- Use `.agent/` as scratchpad (plans, notes, hypotheses, checklists).
- Store learned strategies in `.data/skillbooks/skillbook.json` (structured) and `.data/skillbooks/skillbook.md` (human-readable).
- Store per-iteration summaries in `.data/logs/ace-loop/` (optional).

Skillbook format and templates live in `references/`:
- `skills/public/codex-ace-loop/references/skillbook-format.md`
- `skills/public/codex-ace-loop/references/reflection-template.md`

## Loop Protocol

### 0) Initialize (once per task)

- Ensure the working directory is a git repo; if not, initialize it.
- Create `.agent/` and `.data/skillbooks/` if missing.
- Load `skillbook.json` if it exists; otherwise create an empty one.
- Ask the user to confirm the stall threshold (default: stop after 4 iterations with no meaningful commits).

### 1) Inject (start of every iteration)

- Summarize top strategies from `skillbook.md` (or generate it from `skillbook.json`) into a short “Learned Strategies” block.
- Use only strategies relevant to the current task; do not dump the whole skillbook.

### 2) Execute (small, testable chunks)

- Make the smallest change that moves the task forward.
- Prefer one logical change per iteration.
- Commit after each file edit or each small logical unit (to enable stall detection).
- Prefer targeted tests for touched code first; expand to broader tests after confidence increases.

### 3) Verify (collect evidence)

- Record what was run and what happened: failing tests, error messages, lint output, performance numbers, screenshots, etc.
- Prefer exact error strings and short excerpts over vague summaries.

### 4) Reflect (convert evidence → learnings)

- Use `references/reflection-template.md` as the shape.
- Extract 1–5 learnings per iteration.
- Ensure each learning is atomic (one concept) and evidence-based.

### 5) Learn (update the skillbook)

- Update `skillbook.json` using add/update/tag/remove operations.
- Keep skills as imperative commands, not observations.
- Prefer UPDATE over ADD when the meaning is already present.
- Keep or merge duplicates; avoid paraphrase bloat.

### 6) Decide (continue vs stop)

- If the task is complete and verification passes, stop and summarize.
- If there were no meaningful commits this iteration, increment stall count.
- Stop when stall count reaches the threshold; present the best next-step suggestion (what to try, what to ask, what to unblock).

## Skill Writing Rules (for new skills)

- Use imperative wording (command form).
- Keep it atomic; split on “and/also/plus”.
- Keep it specific; avoid vague words (“proper”, “appropriate”, “various”).
- Avoid filler (“be careful”, “remember to”, “make sure to”).
- Prefer ≤ 15 words when possible.
- Include evidence in `evidence` field (short, concrete, reproducible).

## Safety

- Avoid destructive commands unless explicitly asked (e.g., `rm`, `git reset --hard`).
- Prefer reversible changes and small diffs.
- Ask before running long or potentially expensive commands when appropriate.
