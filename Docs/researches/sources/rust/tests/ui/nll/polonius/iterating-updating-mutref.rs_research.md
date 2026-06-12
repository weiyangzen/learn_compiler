# Research: sources/rust/tests/ui/nll/polonius/iterating-updating-mutref.rs

## Purpose
Polonius/NLL borrow-checker UI regression test. Source comments identify this as: These are some examples of iterating through and updating a mutable ref, similar in spirit to the linked-list-like pattern of #46859/#48001 where the polonius alpha analysis shows imprecision, unlike the datalog implementation. They differ in that after the loans prior to the loop are either not live after the loop, or with control flow and outlives relationships that are simple enough for the reachability It compares or targets Polonius-sensitive loan analysis where requested by directives.

## Important APIs/Data Structures
3 `struct` item(s): `List`, `Decoder`, `BufRead`; 2 `impl` block(s); 6 `fn` item(s): `to_refs`, `to_refs2`, `next`, `fill_buf`, `decode`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, generic parameters.

## Control Flow
The test exercises `if`/conditional branches, loops, early `return` paths, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds.

## Dependencies
Explicit dependencies include `Box` allocation/ownership, `Vec`/vector allocation.

## Integration Points
Integrated with Rust UI compiletest as a Polonius/NLL comparison or targeted Polonius regression. Revision directives make the same source participate in multiple compile modes. Custom compile flags are part of the expected behavior. The compile-only success path is intentional.

## Risks
Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Polonius and legacy borrow checking may intentionally diverge, so revisions and flags must stay aligned.

## Test/Build Signals
Compiletest directives: `@ ignore-compare-mode-polonius (explicit revisions)`; `@ revisions: nll polonius legacy`; `@ [nll] known-bug: #46859`; `@ [polonius] check-pass`; `@ [polonius] compile-flags: -Z polonius=next`; `@ [legacy] check-pass`; `@ [legacy] compile-flags: -Z polonius=legacy`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
