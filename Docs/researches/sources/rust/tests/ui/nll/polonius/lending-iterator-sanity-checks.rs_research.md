# Research: sources/rust/tests/ui/nll/polonius/lending-iterator-sanity-checks.rs

## Purpose
Polonius/NLL borrow-checker UI regression test. Source comments identify this as: Some sanity checks for lending iterators with GATs. This is just some non-regression tests ensuring the polonius alpha analysis, the datalog implementation, and NLLs agree in these common cases of overlapping yielded items. It compares or targets Polonius-sensitive loan analysis where requested by directives.

## Important APIs/Data Structures
1 `trait` item(s): `LendingIterator`; 1 `type` item(s): `Item`; 7 `fn` item(s): `next`, `use_live`, `drop_live`, `manually_non_overlapping`, `items_have_no_borrows`, `items_are_copy`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, associated types/constants, generic parameters.

## Control Flow
The test exercises `if`/conditional branches, loops, early `return` paths, method or function calls, moves/assignments, borrows/reborrows, drop/destructor interaction, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include standard library paths.

## Integration Points
Integrated with Rust UI compiletest as a Polonius/NLL comparison or targeted Polonius regression. Revision directives make the same source participate in multiple compile modes. Custom compile flags are part of the expected behavior.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Polonius and legacy borrow checking may intentionally diverge, so revisions and flags must stay aligned.

## Test/Build Signals
Compiletest directives: `@ ignore-compare-mode-polonius (explicit revisions)`; `@ revisions: nll polonius legacy`; `@ [polonius] compile-flags: -Z polonius=next`; `@ [legacy] compile-flags: -Z polonius=legacy`. Inline compiletest diagnostics include 2 error. Representative markers: L20: `//~^ ERROR cannot borrow `*t` as mutable more than once at a time`; L32: `//~^ ERROR cannot borrow `*t` as mutable more than once at a time`.
