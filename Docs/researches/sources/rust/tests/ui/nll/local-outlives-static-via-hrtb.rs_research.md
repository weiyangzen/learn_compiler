# Research: sources/rust/tests/ui/nll/local-outlives-static-via-hrtb.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Test that we handle the case when a local variable is borrowed for `'static` due to an outlives constraint involving a region in an incompatible universe It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
2 `trait` item(s): `Outlives`, `Reference`; 2 `impl` block(s); 2 `type` item(s): `AssociatedType`, `AssociatedType`; 3 `fn` item(s): `assert_static_via_hrtb`, `assert_static_via_hrtb_with_assoc_type`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 2 error. Representative markers: L24: `//~ ERROR `local` does not live long enough`; L25: `//~ ERROR `local` does not live long enough`. Runtime or const-result assertions are present and should remain semantically equivalent.
