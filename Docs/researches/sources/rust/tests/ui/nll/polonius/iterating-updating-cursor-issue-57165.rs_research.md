# Research: sources/rust/tests/ui/nll/polonius/iterating-updating-cursor-issue-57165.rs

## Purpose
Polonius/NLL borrow-checker UI regression test. Source comments identify this as: An example from #57165 of the linked-list cursor-like pattern of #46859/#48001, where the polonius alpha analysis shows the same imprecision as NLLs, unlike the datalog implementation. It compares or targets Polonius-sensitive loan analysis where requested by directives.

## Important APIs/Data Structures
1 `struct` item(s): `X`; 3 `fn` item(s): `no_control_flow`, `conditional`, `conditional_with_indirection`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: mutable references, generic parameters.

## Control Flow
The test exercises `if`/conditional branches, loops, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include `Box` allocation/ownership.

## Integration Points
Integrated with Rust UI compiletest as a Polonius/NLL comparison or targeted Polonius regression. Revision directives make the same source participate in multiple compile modes. Custom compile flags are part of the expected behavior. The compile-only success path is intentional.

## Risks
Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Polonius and legacy borrow checking may intentionally diverge, so revisions and flags must stay aligned.

## Test/Build Signals
Compiletest directives: `@ ignore-compare-mode-polonius (explicit revisions)`; `@ revisions: nll polonius legacy`; `@ [nll] known-bug: #57165`; `@ [polonius] known-bug: #57165`; `@ [polonius] compile-flags: -Z polonius=next`; `@ [legacy] check-pass`; `@ [legacy] compile-flags: -Z polonius=legacy`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
