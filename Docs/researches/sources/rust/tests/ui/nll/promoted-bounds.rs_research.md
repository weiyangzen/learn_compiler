# Research: sources/rust/tests/ui/nll/promoted-bounds.rs

## Purpose
NLL borrow-checker UI regression test focused on `promoted-bounds`. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
2 `fn` item(s): `shorten_lifetime`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, generic parameters.

## Control Flow
The test exercises `if`/conditional branches, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L19: `//~ ERROR does not live long enough`.
