# Research: sources/rust/tests/ui/nll/ty-outlives/projection-implied-bounds.rs

## Purpose
NLL type-outlives and well-formedness UI test. Source comments identify this as: Test that we can deduce when projections like `T::Item` outlive the function body. Test that this does not imply that `T: 'a` holds. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
6 `fn` item(s): `twice`, `generic1`, `invoke1`, `generic2`, `invoke2`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, closures/coroutines, generic parameters.

## Control Flow
The test exercises closures, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include `std::cell::Cell`, standard library paths.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L29: `//~^ ERROR the parameter type `T` may not live long enough`.
