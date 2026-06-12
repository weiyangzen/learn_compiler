# Research: sources/rust/tests/ui/nll/polonius/iterating-updating-cursor-issue-63908.rs

## Purpose
Polonius/NLL borrow-checker UI regression test. Source comments identify this as: An example from #63908 of the linked-list cursor-like pattern of #46859/#48001, where the polonius alpha analysis shows the same imprecision as NLLs, unlike the datalog implementation. It compares or targets Polonius-sensitive loan analysis where requested by directives.

## Important APIs/Data Structures
1 `struct` item(s): `Node`; 1 `type` item(s): `List`; 2 `fn` item(s): `remove_last_node_recursive`, `remove_last_node_iterative`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: mutable references, associated types/constants, generic parameters.

## Control Flow
The test exercises `if`/conditional branches, loops, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds.

## Dependencies
Explicit dependencies include `Box` allocation/ownership.

## Integration Points
Integrated with Rust UI compiletest as a Polonius/NLL comparison or targeted Polonius regression. Revision directives make the same source participate in multiple compile modes. Custom compile flags are part of the expected behavior. The compile-only success path is intentional.

## Risks
Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Polonius and legacy borrow checking may intentionally diverge, so revisions and flags must stay aligned.

## Test/Build Signals
Compiletest directives: `@ ignore-compare-mode-polonius (explicit revisions)`; `@ revisions: nll polonius legacy`; `@ [nll] known-bug: #63908`; `@ [polonius] known-bug: #63908`; `@ [polonius] compile-flags: -Z polonius=next`; `@ [legacy] check-pass`; `@ [legacy] compile-flags: -Z polonius=legacy`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
