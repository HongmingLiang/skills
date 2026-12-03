# skills

Agent skills, one directory each under `skills/`.

| Skill | What it does |
| --- | --- |
| [nylas-tasks](docs/nylas-tasks.md) | Read-only Nylas mail and calendar access for agents |

A skill directory holds only what the agent reads at run time -- `SKILL.md`,
`rules/`, `reference/`, `scripts/` -- because the installer copies the folder
verbatim. Prose about a skill lives under `docs/`. Install a single one with
`-s`, for example:

```bash
npx skills add https://github.com/HongmingLiang/skills -s nylas-tasks -y
```
