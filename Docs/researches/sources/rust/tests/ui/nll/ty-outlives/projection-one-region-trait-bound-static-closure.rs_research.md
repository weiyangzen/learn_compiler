# Research: sources/rust/tests/ui/nll/ty-outlives/projection-one-region-trait-bound-static-closure.rs

## Purpose
NLL type-outlives and well-formedness UI test. Source comments identify this as: Test cases where we constrain `<T as Anything<'b>>::AssocType` to outlive `'static`. In this case, we don't get any errors, and in fact we don't even propagate constraints from the closures to the callers. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
1 `trait` item(s): `Anything`; 1 `type` item(s): `AssocType`; 8 `fn` item(s): `with_signature`, `require`, `no_relationships_late`, `no_relationships_early`, `projection_outlives`, `elements_outlive`, `one_region`, `main`. feature gates: `rustc_attrs`; lint attributes: `allow(warnings)`. Key language surfaces: lifetimes, associated types/constants, closures/coroutines, generic parameters.

## Control Flow
The test exercises `if`/conditional branches, closures, method or function calls, borrows/reborrows, generic or HRTB bounds, trait object/projection forms, const/static evaluation.

## Dependencies
Explicit dependencies include `std::cell::Cell`, standard library paths.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. Custom compile flags are part of the expected behavior. The compile-only success path is intentional.

## Risks
Nightly feature gates make the test sensitive to language feature stabilization or renaming.

## Test/Build Signals
Compiletest directives: `@ compile-flags:-Zverbose-internals`; `@ check-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
