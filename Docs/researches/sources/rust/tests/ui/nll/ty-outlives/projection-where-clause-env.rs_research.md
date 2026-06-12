# Research: sources/rust/tests/ui/nll/ty-outlives/projection-where-clause-env.rs

## Purpose
NLL type-outlives and well-formedness UI test. Source comments identify this as: Test that when we have a `<T as MyTrait<'a>>::Output: 'a` relationship in the environment we take advantage of it.  In this case, that means we **don't** have to prove that `T: 'a`. Regression test for #53121. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
1 `trait` item(s): `MyTrait`; 1 `type` item(s): `Output`; 3 `fn` item(s): `foo`, `bar`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, borrows/reborrows, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. The compile-only success path is intentional.

## Risks
The main risk is over-simplifying the minimized source and losing the compiler behavior it was preserving.

## Test/Build Signals
Compiletest directives: `@ check-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
