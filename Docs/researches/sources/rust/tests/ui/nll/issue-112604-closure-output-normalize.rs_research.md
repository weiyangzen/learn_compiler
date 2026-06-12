# Research: sources/rust/tests/ui/nll/issue-112604-closure-output-normalize.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Same as `Trait`, but using HKTs rather than GATs It stresses normalization while computing NLL region constraints and diagnostics.

## Important APIs/Data Structures
4 `trait` item(s): `HKT`, `WithLifetime`, `Trait`, `HTrait`; 4 `impl` block(s); 8 `type` item(s): `Of`, `T`, `Of`, `Gat`, `Gat`, `Hat`, `Hat`, `Gat`; 3 `fn` item(s): `existential`, `dyn_hoops`, `main`; 1 `mod` item(s): `higher_kinded_types`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, closures/coroutines, generic parameters.

## Control Flow
The test exercises loops, closures, method or function calls, moves/assignments, generic or HRTB bounds, trait object/projection forms, module declarations.

## Dependencies
Explicit dependencies include `higher_kinded_types::*`, `Box` allocation/ownership.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. Revision directives make the same source participate in multiple compile modes. Custom compile flags are part of the expected behavior. The compile-only success path is intentional.

## Risks
Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
Compiletest directives: `@check-pass`; `@ revisions: current next`; `@ ignore-compare-mode-next-solver (explicit revisions)`; `@[next] compile-flags: -Znext-solver`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
