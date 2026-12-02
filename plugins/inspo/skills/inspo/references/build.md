# build: make a component from an entry and verify it

Read `component-standard.md` first. Done when: the component passes verification with results recorded in `reference/compare.md`, or three rounds are used and the remaining gaps are listed for the user.

## Steps

1. **Read** the entry. Re-open the source URL and capture its exact behaviour: structure, sizes, colours, fonts, animation duration and easing, states.
2. **Libraries.** List any library the build needs beyond the approved set. Ask the user before using one.
3. **Helper skills.** Load the ones in `helper-skills.md` that apply (animation, gestures, mobile).
4. **Build** `components/<category>/<sub-category?>/<name>/` with every file in the standard: `index.tsx`, `demo.tsx`, `meta.ts`, `README.md`, `AI.md`, `PROMPT.md`, `reference/`. Write an own implementation inspired by the source. Copy code verbatim only when its license allows, and say so in the README.
5. **Link.** Set `Linked component` in the entry. Run the gallery's registry script (`pnpm registry` in the library repo) so the gallery lists it.
6. **Verify** after the first full build, then after each fix round, at most 3 rounds. Use the isolated Chrome DevTools browser; never touch another session's tabs.
   - Screenshots of source and component at 375 px (touch emulation) and 1440 px, side by side.
   - Measured values with `evaluate_script`: sizes, colours, fonts, duration, easing.
   - Every feature and state: hover, focus, active, keyboard, touch, reduced motion.
   - Write the outcome to `reference/compare.md`.
7. **Report** what matches, what differs, and what is open.

Take screenshots only when a measured value cannot show the difference.
