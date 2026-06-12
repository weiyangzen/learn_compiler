# Research: sources/rust/tests/ui/never_type/never_pattern/never-pattern-as-closure-param-141592.rs

## Purpose
This UI test exercises never type checking, fallback, and diagnostics through `never-pattern-as-closure-param-141592`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function example`, `function function_param_never`, `function generic_never`, `function main`, `enum Never`.
- Attributes visible in the source include `#![feature(never_patterns)]`, `#![allow(incomplete_features)]`.
- Size signal: 25 total line(s), 19 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include match expressions.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Feature gates/unstable attributes: `#![feature(never_patterns)]`.

## Integration Points
The test integrates with never type fallback, coercions, pattern exhaustiveness, and edition/lint behavior. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- No explicit harness directives were found; default UI compile behavior applies.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR mismatched types`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
