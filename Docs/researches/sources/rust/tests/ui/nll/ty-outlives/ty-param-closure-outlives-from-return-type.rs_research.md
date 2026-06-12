# Research: sources/rust/tests/ui/nll/ty-outlives/ty-param-closure-outlives-from-return-type.rs

## Purpose
NLL type-outlives and well-formedness UI test. Source comments identify this as: Here, the closure winds up being required to prove that `T: 'a`.  In principle, it could know that, except that it is type-checked in a fully generic way, and hence it winds up with a propagated requirement that `T: '?2`, where `'?2` appears in the return type. The caller makes the mapping from `'?2` to It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
6 `fn` item(s): `with_signature`, `no_region`, `correct_region`, `wrong_region`, `outlives_region`, `main`. feature gates: `rustc_attrs`; lint attributes: `allow(warnings)`. Key language surfaces: lifetimes, associated types/constants, closures/coroutines, generic parameters.

## Control Flow
The test exercises early `return` paths, closures, method or function calls, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include `std::fmt::Debug`, standard library paths, `Box` allocation/ownership.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. Custom compile flags are part of the expected behavior.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Nightly feature gates make the test sensitive to language feature stabilization or renaming.

## Test/Build Signals
Compiletest directives: `@ edition:2015..2021`; `@ compile-flags:-Zverbose-internals`. Inline compiletest diagnostics include 2 error. Representative markers: L28: `//~^ ERROR the parameter type `T` may not live long enough`; L43: `//~^ ERROR the parameter type `T` may not live long enough`.
