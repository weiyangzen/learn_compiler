# Research: sources/rust/src/tools/rust-analyzer/editors/code/tsconfig.eslint.json

## Purpose
This TypeScript project file exists specifically for ESLint. It extends the extension's main `tsconfig.json` while adding TypeScript-aware lint coverage for `eslint.config.mts`.

## Important APIs/Data Structures
- `extends` points to `./tsconfig.json`, inheriting compiler options, exclusions, and normal source/test inclusions.
- `include` repeats `src` and `tests` from the base project.
- `include` additionally lists `eslint.config.mts`, which is configuration code that TypeScript compilation does not otherwise need to emit.

## Control Flow
ESLint uses this project file when it needs type information for files outside the main TypeScript project. The base project controls module mode, target, strictness, output directory, and source maps; this overlay only broadens the linted file set.

## Dependencies
It depends on `tsconfig.json`, TypeScript, the configured ESLint parser/plugins, and the local `eslint.config.mts` file. Its correctness is tied to the base config's `rootDir`, `module`, and `moduleResolution` choices.

## Integration Points
This file is consumed by `npm run lint` through the ESLint configuration. It keeps linting for extension implementation, tests, and lint configuration itself under one TypeScript-aware setup.

## Risks
- If base `include` changes, this file must be updated because it intentionally repeats those entries.
- Adding config files here can expose them to stricter compiler options than intended.
- Divergence from the base project can create lint-only diagnostics that do not appear in `npm run typecheck`.

## Test/Build Signals
The main signal is `npm run lint` from `editors/code`. A clean run means ESLint can parse this project and resolve types for `src`, `tests`, and `eslint.config.mts`.
