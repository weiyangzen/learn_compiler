# Research: sources/rust/tests/ui/nll/type-test-universe.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Regression test for #98095: make sure that we detect that S needs to outlive 'static. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
1 `struct` item(s): `Value`; 4 `fn` item(s): `outlives_forall`, `test1`, `test2`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, generic parameters.

## Control Flow
The test exercises loops, method or function calls, borrows/reborrows, generic or HRTB bounds, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 2 error. Representative markers: L12: `//~^ ERROR `S` does not live long enough`; L18: `//~^ ERROR lifetime may not live long enough`.
