# use: copy a component into the current project

Read `component-standard.md` first. Done when: the component builds in the target project, uses only tokens that exist there, and its dependencies are installed with the user's approval.

## Steps

1. **Find** the component under `components/` in the library. Read its `meta.ts` and `AI.md`.
2. **Inspect the target project.** Find its Tailwind setup and theme file, its class-merge helper, its path aliases, its React version.
3. **Map tokens.** For each token in `meta.ts` (`tokens`), find the matching token in the project theme. Missing token: add it to the project theme (list what you add) or map to the nearest existing one. Show the mapping to the user when more than two tokens differ.
4. **Copy** `index.tsx` and `assets/` into the project's component folder. Not `demo.tsx` (test data), `reference/` or the library docs unless the user asks. Pass your own content through the typed props.
5. **Adapt.** Fix the `cn()` import and alias to the project's. Replace Tailwind classes that the project theme lacks. Keep behaviour, timing and accessibility unchanged (see `AI.md` "what not to change").
6. **Dependencies.** Install only what `meta.ts` lists and the project lacks, at the pinned version. Ask before installing. Follow the install steps in `README.md` when the component wraps a library.
7. **Check.** Run the project's typecheck and lint. Report the result.
