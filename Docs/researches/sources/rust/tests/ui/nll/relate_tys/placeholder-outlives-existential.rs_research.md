# Research: sources/rust/tests/ui/nll/relate_tys/placeholder-outlives-existential.rs

## Purpose
NLL type-relation, HRTB, and universe UI test. Source comments identify this as: Test that we correctly handle some cases of placeholder leaks. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
3 `struct` item(s): `Co`, `Inv`, `Contra`; 4 `fn` item(s): `p_outlives_e`, `e_outlives_p_static`, `e_outlives_p_static_err`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, raw pointers/casts, generic parameters.

## Control Flow
The test exercises loops, method or function calls, borrows/reborrows, generic or HRTB bounds, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. Custom compile flags are part of the expected behavior.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression.

## Test/Build Signals
Compiletest directives: `@ compile-flags:-Zno-leak-check`. Inline compiletest diagnostics include 2 error. Representative markers: L14: `//~ ERROR mismatched types [E0308]`; L28: `//~ ERROR lifetime may not live long enough`.
