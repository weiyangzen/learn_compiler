# Research: sources/rust/tests/ui/never_type/basic/auto-traits.rs

## Purpose
This UI test exercises never type checking, fallback, and diagnostics through `auto-traits`. It is primarily compile-pass coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function main`, `function assert_auto`, `function assert_send`, `enum Void`, `trait Auto`.
- Attributes visible in the source include `#![feature(auto_traits)]`, `#![feature(never_type)]`.
- Size signal: 18 total line(s), 13 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control flow is minimal; the test relies mainly on item declarations, type relationships, or single-expression bodies.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- The absence of inline error markers means the important flow signal is successful compilation, running, or stable MIR/debug output generation.

## Dependencies
- Feature gates/unstable attributes: `#![feature(auto_traits)]`; `#![feature(never_type)]`.

## Integration Points
The test integrates with never type fallback, coercions, pattern exhaustiveness, and edition/lint behavior. Its observable contract is the UI harness comparison against pass/build output expectations, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Because this is a pass/build-style regression, the main risk is an internal compiler error, changed MIR/codegen behavior, or an accidentally introduced diagnostic.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- Harness directives present: `check-pass`.
- No inline diagnostic annotations were found, so success is inferred from compile/run/build directives or default pass expectations.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
