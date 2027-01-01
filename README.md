# Skills

Agent skills, installable in Claude Code as a plugin.

## Install

```
/plugin marketplace add arnaupy/skills
/plugin install arnaupy-skills@arnaupy
```

To get later changes, run `/plugin marketplace update arnaupy`, then `/plugin update arnaupy-skills@arnaupy`.

## Skills

| Skill | What it does |
| - | - |
| [socratic-tutor](skills/socratic-tutor/SKILL.md) | Teaches a topic to mastery by asking questions, with a skill map and spaced review |

## Add a skill

1. Create `skills/<name>/SKILL.md` with `name` and `description` in the frontmatter. The folder is picked up automatically.
2. Add a row to the table above.
3. Run `claude plugin validate .`

## License

[MIT](LICENSE). `socratic-tutor` is based on a skill by Jane Street, also under MIT, and keeps its [original license notice](skills/socratic-tutor/LICENSE.md).
