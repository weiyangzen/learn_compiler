# Research: sources/rust/tests/ui/lint/unused/unused-attr-duplicate.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `unused attr duplicate`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `t1`, `xyz`, `name_in_rust`, `export_test`, `no_mangle_test`, `example`, `main`; structs `X`; traits `Trait`; macros `foo`; statics `FOO`; modules `m`, `from_path`; 1 impl block(s); lint attributes `deny(unused_attributes)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `for` loops.

## Dependencies
extern crates `lint_unused_extern_crate`; feature gates or feature-like attributes `feature`, `proc_macro`; test directives `aux-build:lint_unused_extern_crate.rs`, `compile-flags:--test`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. Inline `//~` annotations bind diagnostics to specific spans in compiletest. External crate declarations create cross-crate boundaries for lint, macro, or LTO behavior. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Changing compile flags, revisions, or auxiliary build directives can silently change which compiler phase is exercised. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: aux-build:lint_unused_extern_crate.rs; compile-flags:--test. inline diagnostics: ERROR=25, WARN=12.

## Source-Derived Notes
- Notable comments: Tests for repeating attribute warnings. | Not tested due to extra requirements: | - panic_handler: needs extra setup.
- Lint/topic tokens seen in source: `expect`, `unused`, `ings`, `unused_attributes`, `ed`.
- Macro calls present: `macro_rules`.
