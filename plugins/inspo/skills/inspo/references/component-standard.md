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

## Instances and fidelity

- Build every unique example the source shows, each as its own component instance (own folder, full file set). A variation that only adds extra functionality is documented in `AI.md`, not built.
- Copy the source's look and behaviour exactly. Open the URL in the Chrome DevTools browser, screenshot the original and the instance, compare side by side, measure values with `evaluate_script`, and repeat (at most 3 rounds). Record the result in `reference/compare.md`.
- Each instance sits in a neutral container in its demo (project surface tokens) and has its own tokens: CSS variables `--<instance>-*` defaulting to project tokens or the source's measured values, listed in `meta.ts` and `AI.md`.
- Download assets (fonts, patterns, images, SVGs, icons) from the source through the browser into the instance's `assets/` folder and build with the same files. Record each asset's origin URL and licence (or "not stated") in the README.
- Source is a library with install and usage steps (a web component, a CSS runtime): install it and build the instance with it; do not re-create what it renders. Document install and usage in README, `AI.md` and `PROMPT.md`. Several snippets (vanilla, Vue, React): use the one that fits the stack. Not a library: copy functionality and style.
- Separate component from test data. The component is layout, style and behaviour and takes content through typed props. Names, prices, photos and copy text are test data and live in `demo.tsx` and `assets/`. State the split in `AI.md` and the README.
- Asset licences: an unlicensed source icon is replaced by a similar icon from an openly licensed set (record set and licence). Other unlicensed assets (illustrations, photos) need the user's decision.
- A package younger than the repo's minimum release age goes in `minimumReleaseAgeExclude` only with the user's approval.
- `PROMPT.md` is a self-contained AI prompt: what to build, exact values, the `assets/` files with paths, tokens, features, states and the verification checklist.

## Coverage

Every component covers the points below and documents how in `AI.md`.

- **Reusable only.** Build pieces reusable in website design and implementation. Never build games, game mechanics or one-off art pieces.
- **SEO.** Semantic HTML, real `<a>` links, real text in the DOM (no canvas-only text), correct heading levels, images with `width`, `height` and `alt`, no layout shift.
- **GEO (AI search).** Content machines can quote: plain factual text, clear headings, stable ids, an optional JSON-LD hook where the pattern has a schema.org type.
- **Animation.** Animate `transform` and `opacity`. Take durations and easings from tokens. Keep motion interruptible, with a `prefers-reduced-motion` fallback.
- **Optimization.** No dependency beyond the approved set. Server component by default, with a small `'use client'` island only where state is needed. Lazy-load heavy parts, use passive listeners, do no per-frame work outside the animation.
- Also forced-colors support, and documentation split into `README.md` (developers), `AI.md` and `PROMPT.md` (AI).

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

The gallery detail page shows the demo, features, tokens, code, `PROMPT.md` with a copy button, and the assets. Source links open in a new tab. Analytics and Speed Insights live in the gallery layout only, never in a component.

`features` is per component, for example "infinite loop", "pagination", "arrow navigation", "swipe".
