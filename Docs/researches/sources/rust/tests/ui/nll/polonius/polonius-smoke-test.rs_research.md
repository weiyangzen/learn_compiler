# Research: sources/rust/tests/ui/nll/polonius/polonius-smoke-test.rs

## Purpose
Polonius/NLL borrow-checker UI regression test. Source comments identify this as: Check that Polonius works for simple cases. It compares or targets Polonius-sensitive loan analysis where requested by directives.

## Important APIs/Data Structures
7 `fn` item(s): `return_ref_to_local`, `use_while_mut`, `use_while_mut_fr`, `position_dependent_outlives`, `foo`, `well_formed_function_inputs`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, generic parameters.

## Control Flow
The test exercises `if`/conditional branches, loops, early `return` paths, method or function calls, moves/assignments, borrows/reborrows, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest as a Polonius/NLL comparison or targeted Polonius regression. Revision directives make the same source participate in multiple compile modes. Custom compile flags are part of the expected behavior.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Polonius and legacy borrow checking may intentionally diverge, so revisions and flags must stay aligned.

## Test/Build Signals
Compiletest directives: `@ ignore-compare-mode-polonius (explicit revisions)`; `@ revisions: polonius legacy`; `@ [polonius] compile-flags: -Z polonius=next`; `@ [legacy] compile-flags: -Z polonius=legacy`. Inline compiletest diagnostics include 4 error. Representative markers: L10: `//~ ERROR`; L16: `//~ ERROR`; L22: `//~ ERROR`; L46: `//~ ERROR`.
