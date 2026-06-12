# Research: sources/rust/tests/ui/compiletest-self-test/test-aux-bin.rs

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
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `ignore-cross-compile because aux-bin does not yet support it`, `ignore-remote because aux-bin does not yet support it`, `aux-bin: print-it-works.rs`, `run-pass`. Because this is a compiletest self-test, changes can affect the test runner contract itself, not just compiler behavior.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage.

## Test/Build Signals
Compiletest directives: `ignore-cross-compile because aux-bin does not yet support it`, `ignore-remote because aux-bin does not yet support it`, `aux-bin: print-it-works.rs`, `run-pass`. Build signal: the test must compile and execute successfully under compiletest.
