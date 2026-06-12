# Research: sources/rust/tests/ui/nll/ty-outlives/ty-param-closure-outlives-from-where-clause.rs

## Purpose
NLL type-outlives and well-formedness UI test. Source comments identify this as: Test that we can propagate `T: 'a` obligations to our caller.  See `correct_region` for an explanation of how this test is setup; it's somewhat intricate. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
7 `fn` item(s): `with_signature`, `require`, `no_region`, `correct_region`, `wrong_region`, `outlives_region`, `main`. feature gates: `rustc_attrs`; lint attributes: `allow(warnings)`. Key language surfaces: lifetimes, associated types/constants, closures/coroutines, generic parameters.

## Control Flow
The test exercises `if`/conditional branches, loops, closures, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include `std::cell::Cell`, standard library paths.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. Custom compile flags are part of the expected behavior.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Nightly feature gates make the test sensitive to language feature stabilization or renaming.

## Test/Build Signals
Compiletest directives: `@ compile-flags:-Zverbose-internals`. Inline compiletest diagnostics include 2 error. Representative markers: L33: `//~^ ERROR the parameter type `T` may not live long enough`; L66: `//~^ ERROR the parameter type `T` may not live long enough`.
