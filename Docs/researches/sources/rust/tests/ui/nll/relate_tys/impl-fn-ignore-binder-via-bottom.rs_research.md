# Research: sources/rust/tests/ui/nll/relate_tys/impl-fn-ignore-binder-via-bottom.rs

## Purpose
NLL type-relation, HRTB, and universe UI test. Source comments identify this as: Test that the NLL solver cannot find a solution for `exists<R1> { forall<R1> { R2: R1 } }`. In this test, the impl should match `fn(T)` for some `T`, but we ask it to match `for<'a> fn(&'a ())`. Due to argument contravariance, this effectively requires a `T = &'b ()` where It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
1 `trait` item(s): `Y`; 1 `impl` block(s); 2 `type` item(s): `F`, `F`; 3 `fn` item(s): `make_f`, `make_f`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, closures/coroutines, generic parameters, pattern destructuring.

## Control Flow
The test exercises `match` expressions, loops, closures, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. Custom compile flags are part of the expected behavior.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression.

## Test/Build Signals
Compiletest directives: `@ compile-flags:-Zno-leak-check`. Inline compiletest diagnostics include 3 error. Representative markers: L31: `//~^ ERROR implementation of `Y` is not general enough`; L32: `//~| ERROR implementation of `Y` is not general enough`; L33: `//~| ERROR implementation of `Y` is not general enough`.
