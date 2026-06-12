# Research: sources/rust/tests/ui/nll/mir_check_cast_unsafe_fn.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Here the NLL checker must relate the types in `f` to the types in `g`. These are related via the `UnsafeFnPointer` cast.

## Important APIs/Data Structures
2 `fn` item(s): `bar`, `main`. lint attributes: `allow(dead_code)`. Key language surfaces: lifetimes, generic parameters.

## Control Flow
The test exercises method or function calls, moves/assignments, borrows/reborrows, unsafe blocks or functions, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L8: `//~^ ERROR lifetime may not live long enough`.
