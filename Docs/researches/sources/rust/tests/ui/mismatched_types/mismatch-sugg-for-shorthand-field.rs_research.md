# Research: sources/rust/tests/ui/mismatched_types/mismatch-sugg-for-shorthand-field.rs

## Purpose
This UI test exercises type mismatch diagnostics and suggestions through `mismatch-sugg-for-shorthand-field`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function test1`, `function test2`, `function test3`, `function test4`, `function test5`, `function test6`, `function from`, `function main`, `struct Demo`, `struct A`, `struct B`, `type alias BoxFuture`, `impl From<B> for A`.
- Attributes visible in the source include `#![allow(dead_code)]`, `#![allow(unused_variables)]`.
- Imported APIs/crates include `std::future::Future`, `std::pin::Pin`.
- Notable language/library signals include String values, Option types, Box pointers, trait objects, Pin API.
- Size signal: 78 total line(s), 61 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include match expressions, for loops, async blocks/functions.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Imports/crates referenced in source: `std::future::Future`; `std::pin::Pin`.
- Edition/test mode directives: `edition:2021`.

## Integration Points
The test integrates with type checker expectation handling and diagnostic suggestion machinery. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Edition-specific parsing or capture semantics are part of the contract.

## Test/Build Signals
- Harness directives present: `run-rustfix`; `edition:2021`.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR mismatched types`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
