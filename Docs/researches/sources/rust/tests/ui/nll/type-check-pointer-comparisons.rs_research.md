# Research: sources/rust/tests/ui/nll/type-check-pointer-comparisons.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Check that we assert that pointers have a common subtype for comparisons

## Important APIs/Data Structures
6 `fn` item(s): `compare_const`, `compare_mut`, `compare_fn_ptr`, `compare_hr_fn_ptr`, `compare_const_fn_ptr`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, raw pointers/casts, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 6 error. Representative markers: L5: `//~^ ERROR lifetime may not live long enough`; L6: `//~| ERROR lifetime may not live long enough`; L11: `//~^ ERROR lifetime may not live long enough`; L12: `//~| ERROR lifetime may not live long enough`. Additional markers continue through the file. Runtime or const-result assertions are present and should remain semantically equivalent.
