# Research: sources/rust/tests/ui/nll/promoted-liveness.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Test that promoted that have larger mir bodies than their containing function don't cause an ICE.

## Important APIs/Data Structures
1 `fn` item(s): `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes.

## Control Flow
The test exercises method or function calls, borrows/reborrows.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. The compile-only success path is intentional.

## Risks
The main risk is over-simplifying the minimized source and losing the compiler behavior it was preserving.

## Test/Build Signals
Compiletest directives: `@ check-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
