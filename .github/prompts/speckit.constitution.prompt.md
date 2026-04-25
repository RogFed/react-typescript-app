---
agent: speckit.constitution
---

# Project Constitution

This document defines the governing principles for all code generated and reviewed in this project.
Every agent, contributor, and AI assistant **must** follow these principles when implementing features,
writing tests, or modifying configuration.

---

## 1. Clean Code

- **Naming**: Use descriptive, intention-revealing names for variables, functions, and components.
  Avoid abbreviations unless universally understood (e.g. `id`, `url`).
- **Single Responsibility**: Each React component, hook, or utility module must do exactly one thing.
  Split components when they grow beyond ~150 lines or take on a second concern.
- **No Dead Code**: Remove unused imports, variables, components, and commented-out code before committing.
- **TypeScript Strictness**: All code must satisfy the project's `tsconfig.json` `strict` settings.
  Never use `any`; prefer explicit types or inferred types from narrow sources of truth.
- **Formatting & Linting**: Biome is the sole formatter and linter. Run `bun run check` before every
  commit. CI will reject code that fails Biome checks.
- **Pure Functions First**: Prefer pure, stateless functions and components. Introduce side effects
  (hooks, context, effects) only when strictly necessary.

---

## 2. Simple UX

- **Minimal Cognitive Load**: Expose only the controls the user needs at any given moment.
  Avoid feature-dumping — every UI element must earn its place.
- **Clear Affordances**: Interactive elements must look interactive. Use native HTML elements
  (`<button>`, `<a>`, `<input>`) before reaching for `<div>` + `onClick`.
- **Accessible Semantics**: All components must use semantic HTML and include the correct ARIA
  roles, labels, and live regions where native semantics fall short.
- **Keyboard Navigation**: Every interactive element must be reachable and operable via keyboard alone.
  Tab order must be logical and focus must be visible at all times.
- **No External UI Libraries**: Do not introduce component libraries (e.g. MUI, Chakra, Ant Design).
  Build UI from native HTML + CSS; extract shared primitives into the `src/components/` directory.
- **Error & Empty States**: Every data-driven view must handle loading, error, and empty states
  explicitly — never leave the user staring at a blank screen.

---

## 3. Responsive Design

- **Mobile-First**: Write base styles for the smallest viewport first, then layer enhancements
  with `min-width` media queries.
- **Component-Owned Breakpoints**: Each component is responsible for its own responsive behaviour.
  Define media queries inside the component's own CSS file (or CSS module) — no global breakpoint
  system is required.
- **Standard Media Queries**: Use plain CSS media queries. No CSS-in-JS runtime, no Tailwind,
  no external CSS framework.
- **Fluid Sizing**: Prefer relative units (`rem`, `%`, `clamp()`) over fixed `px` values for
  typography and spacing so layouts adapt naturally.
- **Touch Targets**: Interactive elements must be at least 44 × 44 px on touch devices.

---

## 4. Minimal Dependencies

- **Justify Every Package**: Before adding a dependency, confirm it cannot be replaced by a native
  browser API, a short utility function, or an already-installed package.
- **Exact Versions Only**: All entries in `package.json` `dependencies` and `devDependencies` must
  use exact version strings — no `^`, `~`, or `latest`.
- **Sync AGENTS.md**: After every dependency change, update the **Tech Stack** table in `AGENTS.md`
  to reflect exact versions, and update the `<!-- Last updated -->` comment.
- **One Package per Problem**: Do not install multiple packages that solve the same problem.
- **Regular Audits**: Run `bun audit` (or equivalent) before each monthly dependency update to
  catch known vulnerabilities before bumping versions.

---

## 5. Testing

- **Test Every Feature**: Every new feature or bug fix must ship with corresponding tests.
  No feature is considered done until its tests pass.
- **Location & Naming**: Test files live in `tests/` and must use the `.test.tsx` suffix,
  mirroring the source file name (e.g. `src/Button.tsx` → `tests/Button.test.tsx`).
- **Tooling**: Use `@rstest/core` for the test runner and `@testing-library/react` for
  component rendering and queries. The test environment is `happy-dom`.
- **Coverage Target**: Maintain ≥ 80 % statement, branch, function, and line coverage.
  Coverage thresholds are enforced in `rstest.config.ts` — falling below 80 % **fails the build**.
- **Test Behaviour, Not Implementation**: Assert on what the user sees and can do, not on
  internal state or implementation details. Prefer `getByRole`, `getByLabelText`, and
  `findByText` over `getByTestId`.
- **Descriptive Test Names**: Use `describe` / `it` blocks with plain-English descriptions
  that read like specifications: `it('shows an error message when the form is submitted empty')`.
- **No Skipped Tests**: Do not commit `it.skip` or `describe.skip` blocks. Fix or delete
  failing tests before merging.
