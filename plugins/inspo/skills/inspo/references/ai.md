# AI: skills, MCP servers, articles

The library repo holds an `ai/` folder: `ai/skills/<name>.md`, `ai/mcps/<name>.md` and the generated `ai/index.json`. Articles are library entries with area tag `ai`. The field rules live in the library's `ai/README.md`; read it before any write.

## `ai list`

Read `ai/index.json`. Print items grouped by kind (skills, MCP servers, articles) with name and `useWhen`. Done when every group has its count and every item is on one line.

## `ai recommend`

Pick skills and MCP servers for the current project and task.

1. Read the project signals: `package.json` and lockfile (frameworks, libraries), config files (`next.config`, `tailwind`, `app.json`, `Package.swift`), the file types present, and the user's task in this conversation.
2. Map the signals to stack values from `ai/taxonomy.md` (`react`, `nextjs`, `tailwind`, `gsap`, `expo`, `swift`...). Items with stack `any` always qualify.
3. Read `ai/index.json`. Score each item: stack match, `useWhen` against the task, `pairsWith` of items already chosen. Drop items that do not touch the task.
4. Mark each item installed or not: installed means a folder named like the skill in `~/.claude/skills`, `~/.agents/skills` or the project's `.claude/skills`, or the plugin in `~/.claude/plugins/installed_plugins.json`.
5. Output a ranked list, best first, at most 10: name, kind, one-line reason tied to the project, `install` command, installed yes or no. Put MCP servers after skills.
6. Ask once before installing anything. Run an install only after the user says yes.

Done when each listed item has a reason that names a project signal or the task, and each uninstalled item has its install command.

## `ai add <url|name>`

Add one skill, MCP server or article.

1. Article or general link: run the `add` command (`references/add.md`) and give the entry area tag `ai`. Stop.
2. Skill or MCP server: find its source repo (the user's link, the lock file `~/.agents/.skill-lock.json`, or a web search). Read the repo README and the item's own `SKILL.md` or server docs.
3. Write `ai/skills/<name>.md` or `ai/mcps/<name>.md` in the format of the library's `ai/README.md`. Copy the install command from the README; write `not found` when the source does not state one. Reuse values from `ai/taxonomy.md` before adding new ones.
4. Run `node scripts/build-ai-index.mjs` in the library. Done when the script prints the new count and the item appears in `ai/index.json`.

## Rules

- Public items only. Skip private, employer and client items and say which were skipped.
- Facts only from the source; write `not stated` for the rest.
- Never install, and never edit `index.json` by hand.
- Commit and push only on the user's word.
