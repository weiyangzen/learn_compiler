# Research: sources/rust/tests/ui/nll/ty-outlives/projection-no-regions-closure.rs

## Purpose
NLL type-outlives and well-formedness UI test. Source comments identify this as: Tests closures that propagate an outlives relationship to their creator where the subject is a projection with no regions (`<T as Iterator>::Item`, to be exact). It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
1 `trait` item(s): `Anything`; 1 `impl` block(s); 6 `fn` item(s): `with_signature`, `no_region`, `correct_region`, `wrong_region`, `outlives_region`, `main`. feature gates: `rustc_attrs`; lint attributes: `allow(warnings)`. Key language surfaces: lifetimes, associated types/constants, closures/coroutines, generic parameters.

## Control Flow
The test exercises loops, closures, method or function calls, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include `Box` allocation/ownership.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. Custom compile flags are part of the expected behavior.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Nightly feature gates make the test sensitive to language feature stabilization or renaming.

## Test/Build Signals
Compiletest directives: `@ compile-flags:-Zverbose-internals`. Inline compiletest diagnostics include 2 error. Representative markers: L26: `//~^ ERROR the associated type `<T as Iterator>::Item` may not live long enough`; L43: `//~^ ERROR the associated type `<T as Iterator>::Item` may not live long enough`.
