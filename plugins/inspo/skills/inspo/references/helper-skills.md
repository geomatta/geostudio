# Helper skills

Before `build` or `use`, check which of the skills below are installed (listed in the available-skills list, or under `~/.claude/skills` and `~/.agents/skills`). When any needed skill is missing: name each with its source, ask once, then run `npx skills add <source>` for the approved ones. Install nothing without the user's yes.

| Skill | Source | Needed for |
|---|---|---|
| `animate`, `choreograph`, `gestures`, `mobile-native`, `emil-design-eng`, `review-animations`, `animation-performance` | `emilkowalski/skills` | `build`, `use` |
| `frontend-design` | `anthropics/skills` | `build`, `use` |
| `building-components` | `vercel/components.build` | `build` |
| `shadcn` | `shadcn-ui/ui` | `build`, `use` |
| `composition-patterns` | `vercel-labs/agent-skills` | `build` |
| `gsap-*` | `greensock/gsap-skills` | only components that use GSAP |
| `design-taste-frontend` | `Leonxlnx/taste-skill` | optional: `build` for page-level demos |
| `writing-for-agents` | `mattpocock/skills` | editing this skill |
