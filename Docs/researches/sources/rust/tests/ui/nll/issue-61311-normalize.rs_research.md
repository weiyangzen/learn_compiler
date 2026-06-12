# Research: sources/rust/tests/ui/nll/issue-61311-normalize.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Regression test for #61311 We would ICE after failing to normalize `Self::Proj` in the `impl` below. It stresses normalization while computing NLL region constraints and diagnostics.

## Important APIs/Data Structures
4 `trait` item(s): `Obj`, `Bound`, `HasProj`, `HasProjFn`; 1 `struct` item(s): `Unit`; 2 `impl` block(s); 4 `type` item(s): `Proj`, `Proj`, `Proj`, `Proj`; 3 `fn` item(s): `the_fn`, `the_fn`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, generic or HRTB bounds, trait object/projection forms, const/static evaluation.

## Dependencies
Explicit dependencies include `Box` allocation/ownership.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. The compile-only success path is intentional.

## Risks
Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
Compiletest directives: `@ check-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
