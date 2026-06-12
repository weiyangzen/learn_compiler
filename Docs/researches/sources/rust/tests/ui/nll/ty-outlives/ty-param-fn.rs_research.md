# Research: sources/rust/tests/ui/nll/ty-outlives/ty-param-fn.rs

## Purpose
NLL type-outlives and well-formedness UI test focused on `ty-param-fn`. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
5 `fn` item(s): `no_region`, `correct_region`, `wrong_region`, `outlives_region`, `main`. lint attributes: `allow(warnings)`. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises method or function calls, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include `std::fmt::Debug`, standard library paths, `Box` allocation/ownership.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
Compiletest directives: `@ edition:2015..2021`. Inline compiletest diagnostics include 2 error. Representative markers: L11: `//~^ ERROR the parameter type `T` may not live long enough`; L26: `//~^ ERROR the parameter type `T` may not live long enough`.
