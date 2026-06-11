# Research: sources/perfetto/ui/eslint.config.js

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/ui/eslint.config.js`
- Purpose: current flat-config ESLint setup for the UI, adapting Google config and jsdoc plugin to ESLint 9-era configuration.
- Important configuration: uses `FlatCompat`; manually removes broken deprecated `valid-jsdoc`/`require-jsdoc` from Google config; seeds ignore patterns from `.prettierignore`; applies TS rules to `src/**/*.ts`, including `no-explicit-any`, `consistent-type-imports`, and `no-import-type-side-effects`.
- Dependencies/integration: modern replacement for `.eslintrc.js`; depends on `@eslint/js`, `globals`, `eslint-plugin-jsdoc`, and TypeScript ESLint parser/plugin.
- Risks/study notes: comment notes upstream packaging lag in `eslint-config-google`; only `src/**/*.ts` gets the TS-specific block, so non-`src` TS files are treated differently unless covered elsewhere.
