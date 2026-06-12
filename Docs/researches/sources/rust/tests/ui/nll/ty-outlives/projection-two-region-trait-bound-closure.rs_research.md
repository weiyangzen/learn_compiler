# Research: sources/rust/tests/ui/nll/ty-outlives/projection-two-region-trait-bound-closure.rs

## Purpose
NLL type-outlives and well-formedness UI test. Source comments identify this as: Test cases where we constrain `<T as Anything<'a, 'b>>::AssocType` to outlive `'a` and there are two bounds in the trait definition of `Anything` -- i.e., we know that `AssocType` outlives `'a` and `'b`. In this case, it's not clear what is the best way to satisfy the trait bound, and hence we propagate it to the caller as a type It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
1 `trait` item(s): `Anything`; 1 `type` item(s): `AssocType`; 11 `fn` item(s): `with_signature`, `require`, `no_relationships_late`, `no_relationships_early`, `projection_outlives`, `elements_outlive1`, `elements_outlive2`, `two_regions`, `two_regions_outlive`, `one_region`, `main`. feature gates: `rustc_attrs`; lint attributes: `allow(warnings)`. Key language surfaces: lifetimes, associated types/constants, closures/coroutines, generic parameters.

## Control Flow
The test exercises closures, method or function calls, borrows/reborrows, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include `std::cell::Cell`, standard library paths.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. Custom compile flags are part of the expected behavior.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Nightly feature gates make the test sensitive to language feature stabilization or renaming.

## Test/Build Signals
Compiletest directives: `@ compile-flags:-Zverbose-internals`. Inline compiletest diagnostics include 3 error. Representative markers: L39: `//~^ ERROR may not live long enough`; L49: `//~^ ERROR may not live long enough`; L88: `//~^ ERROR lifetime may not live long enough`.
