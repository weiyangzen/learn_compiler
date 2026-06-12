# Research: sources/rust/tests/ui/nll/maybe-initialized-drop.rs

## Purpose
NLL borrow-checker UI regression test focused on `maybe-initialized-drop`.

## Important APIs/Data Structures
1 `struct` item(s): `Wrap`; 1 `impl` block(s); 2 `fn` item(s): `drop`, `main`. lint attributes: `allow(warnings)`. Key language surfaces: lifetimes, mutable references, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, drop/destructor interaction.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L14: `//~ ERROR cannot assign to `x` because it is borrowed [E0506]`.
