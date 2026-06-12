# Research: sources/rust/tests/ui/nll/polonius/subset-relations.rs

## Purpose
Polonius/NLL borrow-checker UI regression test. Source comments identify this as: Checks that Polonius can compute cases of universal regions errors: "illegal subset relation errors", cases where analysis finds that two free regions outlive each other, without any evidence that this relation holds. returning `y` requires that `'b: 'a`, but it's not known to be true It compares or targets Polonius-sensitive loan analysis where requested by directives.

## Important APIs/Data Structures
5 `fn` item(s): `missing_subset`, `valid_subset`, `implied_bounds_subset`, `transitively_valid_subset`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, generic parameters.

## Control Flow
The test exercises method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest as a Polonius/NLL comparison or targeted Polonius regression. Revision directives make the same source participate in multiple compile modes. Custom compile flags are part of the expected behavior.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Polonius and legacy borrow checking may intentionally diverge, so revisions and flags must stay aligned.

## Test/Build Signals
Compiletest directives: `@ ignore-compare-mode-polonius (explicit revisions)`; `@ revisions: polonius legacy`; `@ [polonius] compile-flags: -Z polonius=next`; `@ [legacy] compile-flags: -Z polonius=legacy`. Inline compiletest diagnostics include 1 error. Representative markers: L13: `//~ ERROR`.
