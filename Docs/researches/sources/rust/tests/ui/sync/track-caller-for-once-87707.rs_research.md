# Research: sources/rust/tests/ui/sync/track-caller-for-once-87707.rs

## Purpose
This Rust UI fixture covers Send/Sync auto-trait and synchronization API diagnostics. It is a UI compiletest test centered on `main` and primarily validates successful compilation, emitted artifacts, or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.

## Control Flow
The test builds trait obligations around synchronization types, references, guards, or closure captures; type checking and auto-trait evaluation produce the important pass/fail result before runtime behavior matters.

## Dependencies
- Direct imports or extern crates: `std::sync::Once`, `std::panic`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; standard synchronization primitives and Send/Sync auto-trait evaluation.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `edition:2018`, `run-fail`, `exec-env:RUST_BACKTRACE=0`, `check-run-results`, `needs-unwind uses catch_unwind`. Rustc invocation integration is visible through `exec-env:RUST_BACKTRACE=0`.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; auto-trait or standard-library synchronization changes can shift the expected Send/Sync obligations.

## Test/Build Signals
Compiletest directives: `edition:2018`, `run-fail`, `exec-env:RUST_BACKTRACE=0`, `check-run-results`, `needs-unwind uses catch_unwind`. Rustc/environment flags: `exec-env:RUST_BACKTRACE=0`. Build signal: compiletest compares the compiler outcome and any associated baseline for this source.
