# Baserow dev skills

Agent skills for developing Baserow: adding registry types, builder elements,
services, runtime formulas and permissions, writing backend, frontend and e2e
tests, profiling slow endpoints, writing changelog entries and reviewing PRs.

The skills assume the agent runs inside a checkout of the
[Baserow monorepo](https://github.com/baserow/baserow). File paths in them are
relative to the monorepo root, and commands use its `just` recipes.

## Install for Claude Code

```
/plugin marketplace add baserow/baserow-dev-skills
/plugin install baserow-dev@baserow-dev-skills
```

## Install for Codex, Cursor and other agents

```
npx skills add baserow/baserow-dev-skills
```

## Add or change a skill

Each skill is a folder under `skills/` with a `SKILL.md`. Its frontmatter
needs two fields:

- `name`: the same as the folder name.
- `description`: what the skill does, then when to use it ("Use when ..."),
  in the words a developer would type: file names, symptoms, error messages.

Keep `SKILL.md` under 500 lines and move long reference material into a
`references/` folder next to it. Check the plugin with
`claude plugin validate .` and the skill list with `npx skills add . --list`.
