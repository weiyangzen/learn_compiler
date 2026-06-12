# Research: sources/rust/tests/ui/nll/lub-if.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Test that we correctly consider the type of `match` to be the LUB of the various arms, particularly in the case where regions are involved. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
5 `fn` item(s): `opt_str0`, `opt_str1`, `opt_str2`, `opt_str3`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters, pattern destructuring.

## Control Flow
The test exercises `match` expressions, `if`/conditional branches, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 2 error. Representative markers: L29: `//~^ ERROR lifetime may not live long enough`; L37: `//~^ ERROR lifetime may not live long enough`.
