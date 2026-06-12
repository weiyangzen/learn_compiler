# Research: sources/rust/tests/ui/nll/ty-outlives/ty-param-fn-body.rs

## Purpose
NLL type-outlives and well-formedness UI test. Source comments identify this as: Test that we assume that universal types like `T` outlive the function body. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
4 `fn` item(s): `region_within_body`, `region_static`, `outlives`, `main`. lint attributes: `allow(warnings)`. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include `std::cell::Cell`, standard library paths.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L18: `//~^ ERROR the parameter type `T` may not live long enough`.
