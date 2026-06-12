# Research: sources/rust/src/tools/tidy/src/extra_checks/rustdoc_js.rs

## Purpose

This helper module implements rustdoc JavaScript extra checks for tidy: npm dependency installation, eslint linting, TypeScript checking, and ECMAScript version checking.

## Important APIs and Data Structures

Important APIs are `has_tool`, `npm_install`, `lint`, `typecheck`, `es_check`, plus helpers `node_module_bin`, `spawn_cmd`, `rustdoc_js_files`, and `run_eslint`.

## Control Flow

`npm_install` delegates to `build_helper::npm::install`. `lint` gathers rustdoc static JS files, runs eslint on them with rustdoc's config, runs eslint on `rustdoc-js/tester.js`, then `extra_checks` separately calls `es_check`. `typecheck` runs `tsc -p` on rustdoc's tsconfig, and `es_check` enforces ES2019 compatibility.

## Dependencies

Dependencies are Node binaries under `outdir/node_modules/.bin`, npm setup, `ignore` directory walking, `build_helper::npm`, process spawning, and the parent `extra_checks::Error` type.

## Integration Points

It integrates with `extra_checks::check_js_lint`, `check_js_typecheck`, and `if-installed` detection for JS tools. It is scoped specifically to rustdoc static JS and rustdoc-js tester files.

## Risks

Risks include missing node_modules, path assumptions for JS configs, process-spawn failures, and walking only `.js` files for lint/ES checks while TypeScript is handled through `tsc`. Bless mode only affects eslint via `--fix`.

## Test and Build Signals

Signals are successful `eslint`, `es-check`, and `tsc` command exits through tidy extra-check diagnostics.
