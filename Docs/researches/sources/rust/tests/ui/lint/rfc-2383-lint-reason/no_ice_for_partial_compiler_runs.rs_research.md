# Research: sources/rust/tests/ui/lint/rfc-2383-lint-reason/no_ice_for_partial_compiler_runs.rs

## Purpose
Exercises RFC 2383 lint expectation/reason handling, checking how `#[expect]`, lint levels, and reason strings are fulfilled or reported. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `no ice for partial compiler runs`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `create_early_lint_pass_expectation`, `main`; lint attributes `expect(while_true)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `while` loops.

## Dependencies
test directives `compile-flags: -Z unpretty=expanded`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Changing compile flags, revisions, or auxiliary build directives can silently change which compiler phase is exercised. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: check-pass; compile-flags: -Z unpretty=expanded; edition: 2015. no inline diagnostic annotations in this source. edition-sensitive: edition: 2015.

## Source-Derived Notes
- Notable comments: This ensures that ICEs like rust#94953 don't happen | This `expect` will create an expectation with an unstable expectation id | `while_true` is an early lint.
- Lint/topic tokens seen in source: `expect`, `ation`, `while_true`.
