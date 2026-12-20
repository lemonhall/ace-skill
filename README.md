# codex-ace-loop

A Codex CLI skill that enforces a tight **Run → Verify → Reflect → Learn** loop for long or complex coding tasks, with a persistent “skillbook” and basic stall detection via git commits.

## What’s in this repo

- `skills/public/codex-ace-loop/SKILL.md`: skill source
- `skills/public/codex-ace-loop/references/`: templates referenced by the skill
- `dist/codex-ace-loop.skill`: packaged skill (zip)
- `ACE_Codex_Loop_Report.md` / `ACE_Codex_Loop_Report.html`: background notes

## Install

### Option A: install the packaged `.skill`

```bash
mkdir -p ~/.codex/skills
unzip -o dist/codex-ace-loop.skill -d ~/.codex/skills
```

### Option B: install from source

```bash
mkdir -p ~/.codex/skills/codex-ace-loop
cp -r skills/public/codex-ace-loop/* ~/.codex/skills/codex-ace-loop/
```

If your Codex setup uses a different skills directory, copy the `codex-ace-loop/` folder there instead.

## Usage (what the skill does)

Activate the skill in your Codex session by name (for example: “use the `codex-ace-loop` skill”).

When active, it guides the agent to:

1. Initialize local working folders (once per task)
2. Execute changes in small, verifiable chunks
3. Collect verification evidence (tests/lint/build output)
4. Reflect evidence into 1–5 atomic “skills”
5. Persist those skills in a skillbook and inject the most relevant ones into the next iteration
6. Stop after a stall threshold (default: 4 iterations with no meaningful commits)

## Files created in your working repo

- `.agent/`: scratchpad (plans, notes, hypotheses, checklists)
- `.data/skillbooks/skillbook.json`: structured persistent skillbook
- `.data/skillbooks/skillbook.md`: human-readable summary
- `.data/logs/ace-loop/`: per-iteration summaries (optional)

If you don’t want these committed, add `.agent/` and `.data/` to your `.gitignore`.

## Requirements / assumptions

- The working directory is a git repo (used for stall detection); initialize git if needed.
- Frequent small commits are part of the workflow.

## Build the package

```bash
mkdir -p dist
( cd skills/public && zip -r ../../dist/codex-ace-loop.skill codex-ace-loop )
unzip -l dist/codex-ace-loop.skill
```

---

> **License notice (2026-12-20):** this repository is licensed under the **MIT + NO CLAUDE License (MITNC-1.0)** — see [LICENSE](LICENSE). It supersedes earlier license statements in this README. Third-party components keep their original licenses. Upstream license: https://github.com/the-shop/mitnc
