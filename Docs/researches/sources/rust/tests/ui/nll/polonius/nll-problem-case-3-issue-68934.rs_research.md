# Research: sources/rust/tests/ui/nll/polonius/nll-problem-case-3-issue-68934.rs

## Purpose
Polonius/NLL borrow-checker UI regression test. Source comments identify this as: This is part of a collection of regression tests related to the NLL problem case 3 that was deferred from the implementation of the NLL RFC, and left to be implemented by polonius. They are from open issues, e.g. tagged fixed-by-polonius, to ensure that the polonius alpha analysis does handle them, as does the datalog implementation. It compares or targets Polonius-sensitive loan analysis where requested by directives.

## Important APIs/Data Structures
2 `enum` item(s): `Either`, `Tree`; 1 `impl` block(s); 1 `fn` item(s): `deep_fetch`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, associated types/constants, generic parameters, pattern destructuring.

## Control Flow
The test exercises `match` expressions, `if`/conditional branches, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest as a Polonius/NLL comparison or targeted Polonius regression. Revision directives make the same source participate in multiple compile modes. Custom compile flags are part of the expected behavior. The compile-only success path is intentional.

## Risks
Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression. Polonius and legacy borrow checking may intentionally diverge, so revisions and flags must stay aligned.

## Test/Build Signals
Compiletest directives: `@ ignore-compare-mode-polonius (explicit revisions)`; `@ revisions: nll polonius legacy`; `@ [nll] known-bug: #68934`; `@ [polonius] check-pass`; `@ [polonius] compile-flags: -Z polonius=next`; `@ [legacy] check-pass`; `@ [legacy] compile-flags: -Z polonius=legacy`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
