# geostudio

A Claude Code plugin marketplace by George Matta.

## Plugins

| Plugin | What it does |
|---|---|
| `inspo` | Save web inspiration links to a library, rebuild them as reusable React components, and use them in any project |

## Install

```bash
/plugin marketplace add geomatta/geostudio
/plugin install inspo@geostudio
```

Without plugins: `npx skills add geomatta/geostudio`.

## inspo commands

Run as `/inspo:inspo <command>` or ask in plain words.

| Command | What it does | Example |
|---|---|---|
| `add <url>` | Explore a link, tag it, write an entry, suggest a component | `add https://example.com/cool-carousel` |
| `build <entry>` | Build a component from an entry and verify it against the source | `build cool-carousel` |
| `find <need>` | Suggest matching entries and components for your task | `find a mobile nav with swipe` |
| `use <component>` | Copy a component into your project and adapt it to your theme | `use carousels/infinite-carousel` |
| `patterns` | Summarise patterns and themes across the library | `patterns` |
| `ai list` | List the library's AI skills, MCP servers and articles | `ai list` |
| `ai recommend` | Rank skills and MCP servers that fit your project and task | `ai recommend` |
| `ai add <url or name>` | Document a skill, MCP server or AI article | `ai add emilkowalski/skills` |
| `slack` | Scan the intake channel for new links and add them (by hand or scheduled) | `slack` |
| `help` | List commands with one example each | `help` |

## Where the library lives

The skill takes the first that applies:

1. `INSPO_LIBRARY` environment variable: path to a library working copy (read and write).
2. `libraryPath` in `~/.claude/inspo/config.json`: same, as a setting.
3. A read-only shallow clone of [geomatta/inspo-library](https://github.com/geomatta/inspo-library) at `~/.claude/inspo-cache`, updated with `git pull` before each use.

Point 1 or 2 at your own copy to start a library of your own.

## Helper skills

`build` and `use` work best with animation and component skills. The skill lists the missing ones and asks before installing any. See `plugins/inspo/skills/inspo/references/helper-skills.md`.

## License

MIT
