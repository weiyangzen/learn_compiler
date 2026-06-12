# Research: sources/rust/tests/ui/sync/atomic-types-not-copyable.rs

## Purpose
This Rust UI fixture covers Send/Sync auto-trait and synchronization API diagnostics. It is a diagnostic test centered on `main` and expects diagnostics such as `cannot move out of a shared reference`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.

## Control Flow
The test builds trait obligations around synchronization types, references, guards, or closure captures; type checking and auto-trait evaluation produce the important pass/fail result before runtime behavior matters.

## Dependencies
- Direct imports or extern crates: `std::ptr`, `std::sync::atomic::*`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; inline diagnostic expectations; standard synchronization primitives and Send/Sync auto-trait evaluation.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Diagnostic matching integrates with inline `//~` annotations for `cannot move out of a shared reference`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; auto-trait or standard-library synchronization changes can shift the expected Send/Sync obligations.

## Test/Build Signals
Compiletest directives: none; default UI compile behavior applies. Expected errors: 1 unique diagnostic tokens, including `cannot move out of a shared reference`.
