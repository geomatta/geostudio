# Component standard

The library repo's `CLAUDE.md` is the authority; this is the summary the skill needs.

## Stack and dependencies

- React + TypeScript + Tailwind. Self-contained, copy-paste (shadcn style), not an npm package.
- Approved without asking: `react`, `class-variance-authority`, `clsx`, `tailwind-merge`, `@radix-ui/react-slot`, `tw-animate-css`. Every other library needs the user's approval, and goes in the README and `meta.ts`.
- Merge classes with `cn()` from `@/styles/utils`. Alias `@/*` is `./src/*`.

## Tokens

- Use only tokens the library theme defines (`src/styles/theme.css`). Tailwind default classes (`bg-gray-100`, `md:`, `shadow-md`) generate no CSS there; ESLint flags them.
- Name tokens by role (`--color-surface`, `--radius-card`). Breakpoints: `tablet` 1024 px, `desktop` 1440 px, mobile-first.
- A component may expose its own CSS variables that default to project tokens (`--carousel-gap: var(--spacing-4)`).
- List every token used in `meta.ts` (`tokens`) and `AI.md`.

## Behaviour

- Mobile-first. Pointer events for swipe and drag. Tap targets at least 44 px. Nothing hover-only. Handle `touch-action` and safe areas.
- WCAG 2.2 AA. ARIA Authoring Practices pattern for the widget type. Full keyboard support. Visible focus. `prefers-reduced-motion` fallback.
- Match the source's style, behaviour and functionality.

## Files

| File | For | Content |
|---|---|---|
| `index.tsx` | everyone | the component |
| `demo.tsx` | gallery | demo with realistic content |
| `meta.ts` | gallery and skill | `defineMeta({ title, category, subCategory, tags, features, tokens, sourceUrl, entry, dependencies })` |
| `README.md` | developers | what it does, features, usage, props, customising, credit with source URL and license |
| `AI.md` | AI | anatomy, values, timing and easing, states, a11y contract, responsive and touch behaviour, edge cases, what not to change |
| `PROMPT.md` | developers | copy-paste prompt (`Build <name> from the inspo library at <url>, read AI.md, then work through this checklist`) plus a manual checklist: each feature, each state, keyboard, 375 px with touch, reduced motion |
| `reference/` | verification | source screenshots and `compare.md` |

`features` is per component, for example "infinite loop", "pagination", "arrow navigation", "swipe".
