# Research: sources/rust/tests/ui/nll/reference-carried-through-struct-field.rs

## Purpose
NLL borrow-checker UI regression test focused on `reference-carried-through-struct-field`.

## Important APIs/Data Structures
1 `struct` item(s): `Wrap`; 2 `fn` item(s): `foo`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, generic parameters.

## Control Flow
The test exercises method or function calls, moves/assignments, borrows/reborrows.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L6: `//~ ERROR cannot use `x` because it was mutably borrowed [E0503]`.
