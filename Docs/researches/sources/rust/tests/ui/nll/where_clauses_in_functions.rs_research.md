# Research: sources/rust/tests/ui/nll/where_clauses_in_functions.rs

## Purpose
NLL borrow-checker UI regression test focused on `where_clauses_in_functions`. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
3 `fn` item(s): `foo`, `bar`, `main`. lint attributes: `allow(dead_code)`. Key language surfaces: lifetimes, generic parameters.

## Control Flow
The test exercises method or function calls, borrows/reborrows, generic or HRTB bounds.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L12: `//~^ ERROR lifetime may not live long enough`.
