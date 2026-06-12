# Research: sources/rust/tests/ui/nll/ty-outlives/ty-param-implied-bounds.rs

## Purpose
NLL type-outlives and well-formedness UI test. Source comments identify this as: Test that we assume that universal types like `T` outlive the function body. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
4 `fn` item(s): `twice`, `generic`, `invoke`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, closures/coroutines, generic parameters.

## Control Flow
The test exercises closures, method or function calls, borrows/reborrows, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include `std::cell::Cell`, standard library paths.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. Custom compile flags are part of the expected behavior. The compile-only success path is intentional.

## Risks
The main risk is over-simplifying the minimized source and losing the compiler behavior it was preserving.

## Test/Build Signals
Compiletest directives: `@ compile-flags:-Zverbose-internals`; `@ check-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
