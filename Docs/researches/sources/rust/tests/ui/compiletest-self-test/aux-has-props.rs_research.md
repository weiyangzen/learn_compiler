# Research: sources/rust/tests/ui/compiletest-self-test/aux-has-props.rs

## Purpose
This Rust UI test covers compiletest harness behavior, directives, and auxiliary-crate handling. It is a compile-pass/run-pass regression fixture centered on `main` and primarily validates successful compilation or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.

## Control Flow
Control flow is split between compiletest metadata handling and tiny Rust entry points or auxiliary crates. The file exists to make the harness observe directives, revisions, expected errors, environment variables, or aux-build products.

## Dependencies
- Direct imports or extern crates: `aux_with_props`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; auxiliary crates: aux_with_props.rs.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `edition: 2024`, `aux-build: aux_with_props.rs`, `compile-flags: --check-cfg=cfg(this_is_aux)`, `run-pass`. Auxiliary build integration depends on `aux_with_props.rs`. Rustc invocation integration is visible through `compile-flags: --check-cfg=cfg(this_is_aux)`. Because this is a compiletest self-test, changes can affect the test runner contract itself, not just compiler behavior.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; auxiliary crate changes can alter the visible cross-crate behavior under test.

## Test/Build Signals
Compiletest directives: `edition: 2024`, `aux-build: aux_with_props.rs`, `compile-flags: --check-cfg=cfg(this_is_aux)`, `run-pass`. Rustc/environment flags: `compile-flags: --check-cfg=cfg(this_is_aux)`. Build signal: the test must compile and execute successfully under compiletest.
