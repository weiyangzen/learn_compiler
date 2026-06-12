# Research: sources/rust/tests/ui/nll/user-annotations/normalization-infer.rs

## Purpose
NLL user-annotation and MIR type-checking UI test. Source comments identify this as: Annnotations may contain projection types with inference variables as input. Make sure we don't get ambiguities when normalizing them. Single impl. It stresses normalization while computing NLL region constraints and diagnostics.

## Important APIs/Data Structures
2 `trait` item(s): `Tr`, `Tr`; 3 `impl` block(s); 1 `type` item(s): `Alias`; 4 `fn` item(s): `test1`, `test2`, `temp`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, closures/coroutines, generic parameters.

## Control Flow
The test exercises loops, closures, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
Compiletest directives: `@ check-fail`. Inline compiletest diagnostics include 9 error. Representative markers: L11: `//~ ERROR type `A``; L12: `//~ ERROR type `B``; L13: `//~ ERROR type `C``; L14: `//~ ERROR type `D``. Additional markers continue through the file.
