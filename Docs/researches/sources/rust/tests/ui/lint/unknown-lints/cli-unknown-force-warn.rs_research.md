# Research: sources/rust/tests/ui/lint/unknown-lints/cli-unknown-force-warn.rs

## Purpose
Checks `unknown_lints` behavior across command-line levels, inline attributes, unstable lint names, and diagnostic suggestions. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `cli unknown force warn`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`; lint attributes `warn(unknown_lints)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `for` loops.

## Dependencies
test directives `compile-flags: --force-warn foo-qux`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Changing compile flags, revisions, or auxiliary build directives can silently change which compiler phase is exercised. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: check-pass; compile-flags: --force-warn foo-qux; dont-require-annotations: NOTE. inline diagnostics: NOTE=2, WARN=3.

## Source-Derived Notes
- Notable comments: Checks that rustc correctly errors when passed an invalid lint with | `--force-warn`. This is a regression test for issue #86958..
- Lint/topic tokens seen in source: `force_warn`, `unknown_lints`, `foo_qux`.
