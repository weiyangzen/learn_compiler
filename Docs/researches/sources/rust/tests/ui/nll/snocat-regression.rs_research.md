# Research: sources/rust/tests/ui/nll/snocat-regression.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Regression test from https://github.com/rust-lang/rust/pull/98109 It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
2 `fn` item(s): `negotiate`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, closures/coroutines, generic parameters.

## Control Flow
The test exercises loops, closures, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L8: `//~^ ERROR `S` does not live long enough`.
