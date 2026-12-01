# ProjectKuma Skills

A collection of agent skills, installable with [`npx skills`](https://github.com/vercel-labs/skills).

## Install

```bash
npx skills add ProjectKuma/skills@<skill-name>
```

## Skills

| Skill                                                                    | Description                                                                                                                                                                                                   |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`multi-agent-collaboration`](skills/multi-agent-collaboration/SKILL.md) | Discipline for coordinating multiple concurrent agent sessions that share state — a task queue, a design doc, a git working tree, a memory store. Distilled from real multi-session failures and their fixes. |

## Layout

Each skill is a directory under `skills/` containing a `SKILL.md` file with YAML frontmatter (`name`, `description`, and optional fields). This follows the format expected by the [`npx skills`](https://github.com/vercel-labs/skills) CLI and by Claude Code's own skill discovery.

## License

MIT — see [LICENSE](LICENSE).
