# Research: sources/rust/tests/ui/mismatched_types/suggest-boxed-trait-objects-instead-of-impl-trait.rs

## Purpose
This UI test exercises type mismatch diagnostics and suggestions through `suggest-boxed-trait-objects-instead-of-impl-trait`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function foo`, `function bar`, `function main`, `struct S`, `struct Y`, `trait Trait`, `impl Trait for S`, `impl Trait for Y`, `impl Trait`.
- Attributes visible in the source include `#![allow(dead_code)]`.
- Notable language/library signals include opaque impl Trait.
- Size signal: 29 total line(s), 21 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include match expressions, conditional branches, for loops.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- The file is self-contained apart from the standard/core library items implied by the Rust code and the UI test harness.

## Integration Points
The test integrates with type checker expectation handling and diagnostic suggestion machinery. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.

## Test/Build Signals
- Harness directives present: `run-rustfix`.
- Expected diagnostic annotations found: 2 distinct annotation(s). Representative annotations: `ERROR 'if' and 'else' have incompatible types`; `ERROR 'match' arms have incompatible types`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
