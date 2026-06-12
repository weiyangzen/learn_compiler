# Research: sources/rust/tests/ui/nll/issue-54302-cases.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: example 1 - fails leak check It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
4 `trait` item(s): `Mirror`, `Foo`, `Foo2`, `RefFoo`; 3 `impl` block(s); 2 `type` item(s): `Image`, `Image`; 16 `fn` item(s): `coerce`, `coerce`, `foo`, `foo`, `foo2`, `foo2`, `foo2`, `foo2`, `foo2`, `ref_foo`, `ref_foo`, `coerce_lifetime1`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, trait object/projection forms, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 4 error. Representative markers: L64: `//~^ ERROR not general enough`; L70: `//~^ ERROR not general enough`; L76: `//~^ ERROR not general enough`; L82: `//~^ ERROR not general enough`.
