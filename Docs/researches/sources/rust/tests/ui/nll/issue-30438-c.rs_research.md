# Research: sources/rust/tests/ui/nll/issue-30438-c.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Simplified regression test for #30438, inspired by arielb1. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
1 `trait` item(s): `Trait`; 1 `struct` item(s): `Test`; 1 `impl` block(s); 2 `fn` item(s): `silly`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, early `return` paths, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, trait object/projection forms, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L10: `//~^ ERROR: cannot return reference to local variable `x``.
