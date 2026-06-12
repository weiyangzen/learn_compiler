# Research: sources/rust/tests/ui/never_type/empty-never-array.rs

## Purpose
This UI test exercises never type checking, fallback, and diagnostics through `empty-never-array`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function transmute`, `function main`, `enum Helper`, `type alias safety`, `const u8`.
- Attributes visible in the source include `#![feature(never_type)]`, `#![allow(dead_code)]`.
- Notable language/library signals include printing.
- Size signal: 21 total line(s), 16 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include question-mark propagation, transmute operations.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Feature gates/unstable attributes: `#![feature(never_type)]`.

## Integration Points
The test integrates with never type fallback, coercions, pattern exhaustiveness, and edition/lint behavior. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- Harness directives present: `dont-require-annotations: NOTE`.
- Expected diagnostic annotations found: 2 distinct annotation(s). Representative annotations: `ERROR refutable pattern in local binding`; `NOTE 'Helper::T(_, _)' not covered`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
