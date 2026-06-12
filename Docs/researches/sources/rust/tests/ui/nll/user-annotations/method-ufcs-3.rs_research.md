# Research: sources/rust/tests/ui/nll/user-annotations/method-ufcs-3.rs

## Purpose
NLL user-annotation and MIR type-checking UI test. Source comments identify this as: Unit test for the "user substitutions" that are annotated on each node.

## Important APIs/Data Structures
1 `trait` item(s): `Bazoom`; 1 `impl` block(s); 10 `fn` item(s): `method`, `no_annot`, `annot_underscore`, `annot_reference_any_lifetime`, `annot_reference_static_lifetime`, `annot_reference_named_lifetime`, `annot_reference_named_lifetime_ok`, `annot_reference_named_lifetime_in_closure`, `annot_reference_named_lifetime_in_closure_ok`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, closures/coroutines, generic parameters.

## Control Flow
The test exercises loops, closures, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 3 error. Representative markers: L36: `//~ ERROR`; L43: `//~ ERROR`; L57: `//~ ERROR`.
