# Research: sources/rust/tests/ui/nll/polonius/filtering-lending-iterator-issue-92985.rs

## Purpose
Polonius/NLL borrow-checker UI regression test. Source comments identify this as: This test is an example of a filtering lending iterator with GATs from #92985 (that is similar to NLL problem case #3) to ensure it "works" with the polonius alpha analysis as with the datalog implementation. The polonius analysis only changes how the `Filter::next` function is borrowcked, not the bounds on the predicate from using the GAT. So even if the #92985 limitation is removed, the unrelated It compares or targets Polonius-sensitive loan analysis where requested by directives.

## Important APIs/Data Structures
1 `trait` item(s): `LendingIterator`; 1 `struct` item(s): `Filter`; 2 `type` item(s): `Item`, `Item`; 3 `fn` item(s): `next`, `filter`, `next`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, associated types/constants, generic parameters.

## Control Flow
The test exercises `if`/conditional branches, loops, early `return` paths, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, trait object/projection forms, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest as a Polonius/NLL comparison or targeted Polonius regression. Revision directives make the same source participate in multiple compile modes. Custom compile flags are part of the expected behavior. The compile-only success path is intentional.

## Risks
Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Polonius and legacy borrow checking may intentionally diverge, so revisions and flags must stay aligned.

## Test/Build Signals
Compiletest directives: `@ ignore-compare-mode-polonius (explicit revisions)`; `@ revisions: nll polonius legacy`; `@ [nll] known-bug: #92985`; `@ [polonius] check-pass`; `@ [polonius] compile-flags: -Z polonius=next`; `@ [legacy] check-pass`; `@ [legacy] compile-flags: -Z polonius=legacy`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
