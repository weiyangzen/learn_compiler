# Research: sources/rust/tests/ui/nll/normalization-bounds.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Check that lifetime bounds get checked the right way around with NLL enabled.

## Important APIs/Data Structures
1 `trait` item(s): `Visitor`; 1 `impl` block(s); 2 `type` item(s): `Value`, `Value`; 2 `fn` item(s): `visit_seq`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. The compile-only success path is intentional.

## Risks
The main risk is over-simplifying the minimized source and losing the compiler behavior it was preserving.

## Test/Build Signals
Compiletest directives: `@ check-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
