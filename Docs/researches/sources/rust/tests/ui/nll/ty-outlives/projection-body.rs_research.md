# Research: sources/rust/tests/ui/nll/ty-outlives/projection-body.rs

## Purpose
NLL type-outlives and well-formedness UI test. Source comments identify this as: Test that when we infer the lifetime to a subset of the fn body, it works out. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
1 `trait` item(s): `MyTrait`; 1 `type` item(s): `Output`; 3 `fn` item(s): `foo1`, `bar`, `main`. lint attributes: `allow(dropping_references)`. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, drop/destructor interaction, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. The compile-only success path is intentional.

## Risks
Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
Compiletest directives: `@ check-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
