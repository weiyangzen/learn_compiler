# Research: sources/rust/tests/ui/compiletest-self-test/aux-aux.rs

## Purpose
This Rust UI test covers compiletest harness behavior, directives, and auxiliary-crate handling. It is a compile-pass/run-pass regression fixture centered on `foo`, `main` and primarily validates successful compilation or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `foo`, `main`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.

## Control Flow
Control flow is split between compiletest metadata handling and tiny Rust entry points or auxiliary crates. The file exists to make the harness observe directives, revisions, expected errors, environment variables, or aux-build products.

## Dependencies
- Direct imports or extern crates: `aux_aux_foo::Bar as IndirectBar`, `aux_aux_bar::Bar as DirectBar`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `aux-crate: aux_aux_foo=aux_aux_foo.rs`, `aux-crate: aux_aux_bar=aux_aux_bar.rs`, `edition: 2021`, `compile-flags: --crate-type lib`, `check-pass`. Rustc invocation integration is visible through `compile-flags: --crate-type lib`. Because this is a compiletest self-test, changes can affect the test runner contract itself, not just compiler behavior.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage.

## Test/Build Signals
Compiletest directives: `aux-crate: aux_aux_foo=aux_aux_foo.rs`, `aux-crate: aux_aux_bar=aux_aux_bar.rs`, `edition: 2021`, `compile-flags: --crate-type lib`, `check-pass`. Rustc/environment flags: `compile-flags: --crate-type lib`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
