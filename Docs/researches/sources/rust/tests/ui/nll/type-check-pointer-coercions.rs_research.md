# Research: sources/rust/tests/ui/nll/type-check-pointer-coercions.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Two errors because *mut is invariant

## Important APIs/Data Structures
8 `fn` item(s): `shared_to_const`, `unique_to_const`, `unique_to_mut`, `mut_to_const`, `array_elem`, `array_coerce`, `nested_array`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, raw pointers/casts, generic parameters.

## Control Flow
The test exercises method or function calls, moves/assignments, borrows/reborrows, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 8 error. Representative markers: L2: `//~ ERROR`; L6: `//~ ERROR`; L11: `//~ ERROR`; L12: `//~| ERROR`. Additional markers continue through the file.
