# Contributing to JnJ Skills

## Submitting a Skill Request

Open a GitHub issue with the label `skill-request`:

```markdown
**Skill name:** My Skill Name
**Use case:** One sentence description
**Priority:** HIGH / MEDIUM / LOW
**Requirements:**
- What it takes as input
- What it outputs
- Any integrations needed
```

The community upvotes requests (👍 on the issue). Every Monday, Jimmy & Joe review the top-voted requests and pick the next build.

## Contributing a Skill

1. Fork the repo
2. Create `skills/your-skill-name/`
3. Include: `SKILL.md`, `your-skill-name.py`, `tests/`, `README.md`
4. Skill must pass: `python -m pytest tests/` and `python your-skill-name.py --dry-run`
5. Open a PR — we'll review it on the show

## Skill Requirements

- **Dry-run safe:** All external calls must be gated behind `--live` flag
- **No hard-coded secrets:** Read from env vars or `~/.jim-joe-env`
- **Python 3.11+** with standard library + `requests`, `rich`, `click` only
- **SKILL.md frontmatter:** `name`, `description`, `metadata.type`
- **README.md:** Installation + quick-start (5 min read max)

## Code Style

- Type hints on all public functions
- One short docstring per class/module
- No comments explaining what the code does — only why
