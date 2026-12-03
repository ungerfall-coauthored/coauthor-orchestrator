# Agent wiring (IDE-agnostic source of truth)

Canonical files:

- [../AGENTS.md](../AGENTS.md) — start here
- [rules/](rules/) — policies explicitly referenced by `AGENTS.md`
- [skills/](skills/) — project-discoverable workflows (`coauthor`, etc.)
- [templates/](templates/) — scaffolds for fork sandboxes

Copilot CLI discovers project skills from `.agents/skills/`; keep skills there.
The `.agents/rules/` directory is our storage convention, not an automatic
instruction-discovery path. Keep rule references in the root instruction files.

## Cursor

Optional symlinks from the repo root:

```bash
mkdir -p .cursor
ln -sf ../.agents/skills .cursor/skills
```

Or add `.agents/skills` to your user skill path in Cursor settings.

## Claude Code

Only if explicitly requested for Claude Code, create `CLAUDE.md` at repo root:

```markdown
Read AGENTS.md and follow .agents/rules/*.md before making changes.
```

Symlink skills: `ln -sf ../.agents/skills .claude/skills`

## GitHub Copilot

Optional `.github/copilot-instructions.md`:

```markdown
Follow AGENTS.md and .agents/rules/coauthor-isolation.md.
```

## Generic

Open the repo and point the agent at **AGENTS.md**.
