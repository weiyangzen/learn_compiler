# Research: sources/rust/tests/ui/nll/ty-outlives/ty-param-closure-approximate-lower-bound.rs

## Purpose
NLL type-outlives and well-formedness UI test. Source comments identify this as: Invoke in such a way that the callee knows: - 'a: 'x and it must prove that `T: 'x`. Callee passes along `T: 'a`. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
5 `fn` item(s): `twice`, `generic`, `generic_fail`, `invoke`, `main`. feature gates: `rustc_attrs`; lint attributes: `allow(warnings)`. Key language surfaces: lifetimes, associated types/constants, closures/coroutines, generic parameters.

## Control Flow
The test exercises loops, closures, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include `std::cell::Cell`, standard library paths.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. Custom compile flags are part of the expected behavior.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Nightly feature gates make the test sensitive to language feature stabilization or renaming.

## Test/Build Signals
Compiletest directives: `@ compile-flags:-Zverbose-internals`. Inline compiletest diagnostics include 1 error. Representative markers: L30: `//~^ ERROR the parameter type `T` may not live long enough`.
