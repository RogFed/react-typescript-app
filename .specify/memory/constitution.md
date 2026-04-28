# React TypeScript App — Constitution

## Core Principles

### I. Clean Code
- Use descriptive, intention-revealing names for variables, functions, and components. Avoid abbreviations unless universally understood (e.g. `id`, `url`).
- Each React component, hook, or utility module must do exactly one thing. Split when a component grows beyond ~150 lines or takes on a second concern.
- Remove unused imports, variables, components, and commented-out code before committing.
- All code must satisfy `tsconfig.json` `strict` settings. Never use `any`; prefer explicit or narrowly-inferred types.
- Biome is the sole formatter and linter. Run `bun run check` before every commit. CI rejects code that fails Biome checks.
- Prefer pure, stateless functions and components. Introduce side effects (hooks, context, effects) only when strictly necessary.

### II. Simple UX
- Expose only the controls the user needs at any given moment. Every UI element must earn its place.
- Use native HTML elements (`<button>`, `<a>`, `<input>`) before reaching for `<div>` + `onClick`.
- All components must use semantic HTML and include correct ARIA roles, labels, and live regions where native semantics fall short.
- Every interactive element must be reachable and operable via keyboard alone. Tab order must be logical and focus visible at all times.
- Do not introduce external component libraries (e.g. MUI, Chakra, Ant Design). Build UI from native HTML + CSS; extract shared primitives into `src/components/`.
- Every data-driven view must handle loading, error, and empty states explicitly.

### III. Responsive Design (Mobile-First)
- Write base styles for the smallest viewport first, then layer enhancements with `min-width` media queries.
- Each component is responsible for its own responsive behaviour. Define media queries inside the component's own CSS file — no global breakpoint system required.
- Use plain CSS media queries. No CSS-in-JS runtime, no Tailwind, no external CSS framework.
- Prefer relative units (`rem`, `%`, `clamp()`) over fixed `px` values for typography and spacing.
- Interactive elements must be at least 44 × 44 px on touch devices.

### IV. Minimal Dependencies
- Before adding a dependency, confirm it cannot be replaced by a native browser API, a short utility function, or an already-installed package.
- All entries in `package.json` `dependencies` and `devDependencies` must use exact version strings — no `^`, `~`, or `latest`.
- After every dependency change, update the **Tech Stack** table in `AGENTS.md` and the `<!-- Last updated -->` comment.
- Do not install multiple packages that solve the same problem.
- Run `bun audit` before each monthly dependency update to catch known vulnerabilities.

### V. Testing (NON-NEGOTIABLE)
- Every new feature or bug fix must ship with corresponding tests. No feature is done until its tests pass.
- Test files live in `tests/` with a `.test.tsx` suffix, mirroring the source file (e.g. `src/Button.tsx` → `tests/Button.test.tsx`).
- Use `@rstest/core` for the test runner and `@testing-library/react` for component rendering and queries. Test environment is `happy-dom`.
- Maintain ≥ 80 % statement, branch, function, and line coverage. Thresholds are enforced in `rstest.config.ts` — falling below 80 % **fails the build**.
- Assert on what the user sees and can do, not on internal state or implementation details. Prefer `getByRole`, `getByLabelText`, and `findByText` over `getByTestId`.
- Use `describe` / `it` blocks with plain-English descriptions that read like specifications.
- Do not commit `it.skip` or `describe.skip` blocks. Fix or delete failing tests before merging.

## Quality Gates

- `bun run check` (Biome lint + format) must pass before every commit.
- `bun run test` must pass with coverage ≥ 80 % on all four metrics (statements, branches, functions, lines).
- `bun run build` must succeed with zero errors.

## Governance

This constitution supersedes all other development practices. Amendments require updating this file, the `.github/prompts/speckit.constitution.prompt.md` mirror, and `AGENTS.md` in the same commit.

**Active Plan pointer**: The `<!-- SPECKIT START -->` block in `.github/copilot-instructions.md` contains a `Plan:` line:

```
Plan: .specify/memory/constitution.md
```

- When a new feature plan is activated, the speckit plan agent **must** replace this line with the relative path to the active feature plan (e.g. `Plan: .specify/features/my-feature/plan.md`).
- When the feature is complete, the line **must** be restored to `Plan: .specify/memory/constitution.md`.
- Agents locate this line by matching the prefix `Plan: ` inside the `<!-- SPECKIT START -->` / `<!-- SPECKIT END -->` sentinel pair.

**Version**: 1.0.0 | **Ratified**: 2026-04-27 | **Last Amended**: 2026-04-27
