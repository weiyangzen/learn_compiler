# Research: sources/rust/tests/ui/lint/unused/lint-unused-extern-crate.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `lint unused extern crate`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`; modules `foo`; lint attributes `deny(unused_extern_crates)`, `allow(unused_variables)`, `allow(deprecated)`, `allow(unused_imports)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `if`/`else` branches.

## Dependencies
extern crates `lint_unused_extern_crate5`, `pub`, `lint_unused_extern_crate4`, `lint_unused_extern_crate3`, `lint_unused_extern_crate2`, `lint_unused_extern_crate`; imports `lint_unused_extern_crate2::foo as bar`, `other::*`; test directives `aux-build:lint_unused_extern_crate.rs`, `aux-build:lint_unused_extern_crate2.rs`, `aux-build:lint_unused_extern_crate3.rs`, `aux-build:lint_unused_extern_crate4.rs`, `aux-build:lint_unused_extern_crate5.rs`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. Inline `//~` annotations bind diagnostics to specific spans in compiletest. External crate declarations create cross-crate boundaries for lint, macro, or LTO behavior. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Changing compile flags, revisions, or auxiliary build directives can silently change which compiler phase is exercised. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: aux-build:lint_unused_extern_crate.rs; aux-build:lint_unused_extern_crate2.rs; aux-build:lint_unused_extern_crate3.rs; aux-build:lint_unused_extern_crate4.rs; aux-build:lint_unused_extern_crate5.rs. inline diagnostics: ERROR=2.

## Source-Derived Notes
- Notable comments: even if imported objects aren't used | Test that this is unused even though an earlier `extern crate` is used..
- Lint/topic tokens seen in source: `unused`, `unused_imports`, `unused_variables`, `unused_extern_crates`, `deprecated`.
