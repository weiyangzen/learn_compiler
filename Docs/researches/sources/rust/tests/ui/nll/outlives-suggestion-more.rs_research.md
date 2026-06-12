# Research: sources/rust/tests/ui/nll/outlives-suggestion-more.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Test the more elaborate outlives suggestions. Should suggest: 'a: 'c, 'b: 'd It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
4 `fn` item(s): `foo1`, `foo2`, `foo3`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, generic parameters.

## Control Flow
The test exercises method or function calls, borrows/reborrows, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 7 error. Representative markers: L5: `//~ERROR lifetime may not live long enough`; L6: `//~^ERROR lifetime may not live long enough`; L11: `//~ERROR lifetime may not live long enough`; L12: `//~^ERROR lifetime may not live long enough`. Additional markers continue through the file.
