# Research: sources/rust/tests/ui/nll/polonius/assignment-kills-loans.rs

## Purpose
Polonius/NLL borrow-checker UI regression test. Source comments identify this as: This tests the various kinds of assignments there are. Polonius used to generate `killed` facts only on simple assignments, but not projections, incorrectly causing errors to be emitted for code accepted by NLL. They are all variations from example code in the NLL RFC. It compares or targets Polonius-sensitive loan analysis where requested by directives.

## Important APIs/Data Structures
1 `struct` item(s): `List`; 6 `fn` item(s): `assignment_to_local`, `assignment_to_deref_projection`, `assignment_to_field_projection`, `assignment_to_deref_field_projection`, `assignment_through_projection_chain`, `main`. lint attributes: `allow(dead_code)`. Key language surfaces: mutable references, generic parameters.

## Control Flow
The test exercises `if`/conditional branches, loops, early `return` paths, method or function calls, moves/assignments, borrows/reborrows.

## Dependencies
Explicit dependencies include `Box` allocation/ownership, `Vec`/vector allocation.

## Integration Points
Integrated with Rust UI compiletest as a Polonius/NLL comparison or targeted Polonius regression. Revision directives make the same source participate in multiple compile modes. Custom compile flags are part of the expected behavior. The compile-only success path is intentional.

## Risks
Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Polonius and legacy borrow checking may intentionally diverge, so revisions and flags must stay aligned.

## Test/Build Signals
Compiletest directives: `@ ignore-compare-mode-polonius (explicit revisions)`; `@ revisions: polonius_next polonius`; `@ check-pass`; `@ [polonius_next] compile-flags: -Z polonius=next`; `@ [polonius] compile-flags: -Z polonius`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
