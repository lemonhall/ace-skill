## Skillbook Storage (Codex ACE Loop)

Use `./.data/skillbooks/skillbook.json` for persistence across iterations and sessions.

### Minimal JSON format

```json
{
  "version": 1,
  "next_id": 1,
  "skills": [
    {
      "id": "testing-00001",
      "section": "testing",
      "content": "Run targeted tests for changed code",
      "helpful": 1,
      "harmful": 0,
      "neutral": 0,
      "evidence": "pytest tests/test_x.py passed; full suite later",
      "updated_at": "2026-01-27T00:00:00Z"
    }
  ]
}
```

### ID rule

- Generate IDs as `{section_prefix}-{00001}`.
- Use `section_prefix = section.split()[0].lower()`.

### Scoring rule (for picking “top strategies”)

- `score = helpful - harmful`
- Break ties by higher `helpful`, then most recent `updated_at`.

### Suggested sections

- `workflow`, `repo`, `testing`, `debugging`, `deps`, `release`, `docs`

### Operation model (manual)

Maintain the skillbook by applying one of:

- `ADD`: create a new skill (only if meaning is genuinely new)
- `UPDATE`: rewrite content/evidence or move sections for clarity
- `TAG`: increment `helpful|harmful|neutral` based on observed outcomes
- `REMOVE`: delete or disable duplicates / consistently harmful skills

