# Research: sources/rust/tests/ui/nll/ty-outlives/projection-where-clause-none.rs

## Purpose
NLL type-outlives and well-formedness UI test. Source comments identify this as: Test that we are NOT able to establish that `<T as MyTrait<'a>>::Output: 'a` outlives `'a` here -- we have only one recourse, which is to prove that `T: 'a` and `'a: 'a`, but we don't know that `T: 'a`. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
1 `trait` item(s): `MyTrait`; 1 `type` item(s): `Output`; 3 `fn` item(s): `foo`, `bar`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises method or function calls, borrows/reborrows, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L14: `//~ ERROR the parameter type `T` may not live long enough`.
