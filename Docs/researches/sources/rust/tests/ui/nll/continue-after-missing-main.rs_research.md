# Research: sources/rust/tests/ui/nll/continue-after-missing-main.rs

## Purpose
This UI test exercises non-lexical lifetime borrow checking through `continue-after-missing-main`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function provider`, `function clone_with_extra_bound`, `function create_and_solve_subproblems`, `struct Tableau`, `struct AdaptedMatrixProvider`, `impl Tableau<'adapted_matrix_provider, AdaptedMatrixProvider<'original_data, MP>>`, `impl AdaptedMatrixProvider<'a, T>`.
- Attributes visible in the source include `#![allow(dead_code)]`.
- Size signal: 32 total line(s), 26 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control flow is minimal; the test relies mainly on item declarations, type relationships, or single-expression bodies.
- No conventional `main` entry point is present; the file is intended as a library-style, auxiliary, parser, or missing-entry diagnostic case.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- The file is self-contained apart from the standard/core library items implied by the Rust code and the UI test harness.

## Integration Points
The test integrates with NLL region inference, closure region requirements, and borrow check reporting. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.

## Test/Build Signals
- No explicit harness directives were found; default UI compile behavior applies.
- Expected diagnostic annotations found: 3 distinct annotation(s). Representative annotations: `ERROR: lifetime may not live long enough`; `ERROR: 'tableau' does not live long enough`; `ERROR 'main' function not found in crate`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
