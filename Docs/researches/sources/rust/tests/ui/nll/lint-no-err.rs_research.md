# Research: sources/rust/tests/ui/nll/lint-no-err.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: mir borrowck previously incorrectly set `tainted_by_errors` when buffering lints, which resulted in ICE later on, see #94502.

## Important APIs/Data Structures
1 `struct` item(s): `Repro`; 1 `impl` block(s); 3 `fn` item(s): `get`, `insert`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: mutable references.

## Control Flow
The test exercises method or function calls, moves/assignments, borrows/reborrows.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. The compile-only success path is intentional.

## Risks
Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
Compiletest directives: `@ check-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
