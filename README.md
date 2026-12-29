# Baserow dev skills

Agent skills for developing Baserow: adding registry types, builder elements,
services, runtime formulas and permissions, writing backend, frontend and e2e
tests, profiling slow endpoints, writing changelog entries, fixing security
issues and reviewing PRs.

The skills assume the agent runs inside a checkout of the
[Baserow monorepo](https://github.com/baserow/baserow). File paths in them are
relative to the monorepo root, and commands use its `just` recipes.

## Skill groups

| Plugin | Skills |
| --- | --- |
| `baserow-backend` | manage-backend-layers, baserow-registry, manage-permissions, add-config-env-var, create-in-app-notification, silk-profiler |
| `baserow-builder` | add-update-builder-element-type, builder-data-scopes, core-graph, create-update-service, runtime-formulas, create-update-runtime-formula |
| `baserow-testing` | write-backend-unit-test, write-frontend-unit-test, write-e2e-test |
| `baserow-workflow` | create-changelog, fix-security-issue |
| `baserow-review` | review-pr |

Builder skills point at `baserow-registry` for how registries work, and
`review-pr` links to `manage-backend-layers` and `silk-profiler`. Install
`baserow-backend` alongside `baserow-builder` or `baserow-review`, and add
those skills too when you install `review-pr` on its own.

## Install for Claude Code

Add the marketplace once, then install the groups you want:

```
/plugin marketplace add baserow/baserow-dev-skills
/plugin install baserow-backend@baserow-dev-skills
/plugin install baserow-builder@baserow-dev-skills
/plugin install baserow-testing@baserow-dev-skills
/plugin install baserow-workflow@baserow-dev-skills
/plugin install baserow-review@baserow-dev-skills
```

Run `/reload-plugins` or restart Claude Code afterwards. Updates follow this
repo's main branch.

A plugin is the smallest unit Claude Code installs. To add a single skill
instead, install it with `npx skills` into Claude's own skills folder:

```
npx skills add baserow/baserow-dev-skills -g -a claude-code --skill review-pr
```

Skills added this way do not auto-update; run `npx skills update -g`.

## Install for Codex, Cursor and other agents

Pick skills from a list:

```
npx skills add baserow/baserow-dev-skills -a codex -a cursor
```

Or name them, or take them all:

```
npx skills add baserow/baserow-dev-skills -a codex --skill write-backend-unit-test --skill review-pr
npx skills add baserow/baserow-dev-skills -a codex --skill '*'
```

`npx skills update` pulls the latest versions.

## Add or change a skill

Each skill is a folder under `skills/` with a `SKILL.md`. Its frontmatter
needs two fields:

- `name`: the same as the folder name.
- `description`: what the skill does, then when to use it ("Use when ..."),
  in the words a developer would type: file names, symptoms, error messages.

Add the new folder to one plugin's `skills` list in
`.claude-plugin/marketplace.json`, or Claude Code will not load it.

Keep `SKILL.md` under 500 lines and move long reference material into a
`references/` folder next to it. Check the plugin with
`claude plugin validate .` and the skill list with `npx skills add . --list`.
