# Research: sources/rust/tests/ui/nll/mir_check_cast_closure.rs

## Purpose
NLL borrow-checker UI regression test focused on `mir_check_cast_closure`.

## Important APIs/Data Structures
2 `fn` item(s): `bar`, `main`. lint attributes: `allow(dead_code)`. Key language surfaces: lifetimes, closures/coroutines, generic parameters.

## Control Flow
The test exercises closures, method or function calls, moves/assignments, borrows/reborrows.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L6: `//~^ ERROR lifetime may not live long enough`.
