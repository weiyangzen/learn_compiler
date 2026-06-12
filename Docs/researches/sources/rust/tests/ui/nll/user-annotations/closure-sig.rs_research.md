# Research: sources/rust/tests/ui/nll/user-annotations/closure-sig.rs

## Purpose
NLL user-annotation and MIR type-checking UI test. Source comments identify this as: This test fails if #104478 is fixed before #104477.

## Important APIs/Data Structures
1 `struct` item(s): `Printer`; 1 `impl` block(s); 2 `fn` item(s): `test`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, closures/coroutines, generic parameters.

## Control Flow
The test exercises `if`/conditional branches, closures, method or function calls, moves/assignments, borrows/reborrows.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. The compile-only success path is intentional.

## Risks
The main risk is over-simplifying the minimized source and losing the compiler behavior it was preserving.

## Test/Build Signals
Compiletest directives: `@ check-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
