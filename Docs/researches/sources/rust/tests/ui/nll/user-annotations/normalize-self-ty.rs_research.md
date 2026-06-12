# Research: sources/rust/tests/ui/nll/user-annotations/normalize-self-ty.rs

## Purpose
NLL user-annotation and MIR type-checking UI test. Source comments identify this as: Regression test for #55183: check a case where the self type from the inherent impl requires normalization to be equal to the user-provided type. It stresses normalization while computing NLL region constraints and diagnostics.

## Important APIs/Data Structures
1 `trait` item(s): `Mirror`; 1 `struct` item(s): `Foo`; 2 `impl` block(s); 2 `type` item(s): `Me`, `Me`; 2 `fn` item(s): `m`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, trait object/projection forms, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. The compile-only success path is intentional.

## Risks
The main risk is over-simplifying the minimized source and losing the compiler behavior it was preserving.

## Test/Build Signals
Compiletest directives: `@ check-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
