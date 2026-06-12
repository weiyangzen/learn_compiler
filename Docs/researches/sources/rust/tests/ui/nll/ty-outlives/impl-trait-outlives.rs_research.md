# Research: sources/rust/tests/ui/nll/ty-outlives/impl-trait-outlives.rs

## Purpose
NLL type-outlives and well-formedness UI test focused on `impl-trait-outlives`. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
5 `fn` item(s): `no_region`, `correct_region`, `wrong_region`, `outlives_region`, `main`. lint attributes: `allow(warnings)`. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises method or function calls, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include `std::fmt::Debug`, standard library paths, `Box` allocation/ownership.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. Custom compile flags are part of the expected behavior.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
Compiletest directives: `@ compile-flags:-Zverbose-internals`. Inline compiletest diagnostics include 2 error. Representative markers: L12: `//~^ ERROR the parameter type `T` may not live long enough [E0309]`; L27: `//~^ ERROR the parameter type `T` may not live long enough [E0309]`.
