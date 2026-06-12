# Research: sources/rust/tests/ui/nll/polonius/assignment-to-differing-field.rs

## Purpose
Polonius/NLL borrow-checker UI regression test. Source comments identify this as: Compared to `assignment-kills-loans.rs`, we check here that we do not kill too many borrows. Assignments to the `.1` field projections should leave the borrows on `.0` intact. It compares or targets Polonius-sensitive loan analysis where requested by directives.

## Important APIs/Data Structures
1 `struct` item(s): `List`; 3 `fn` item(s): `assignment_to_field_projection`, `assignment_through_projection_chain`, `main`. lint attributes: `allow(dead_code)`. Key language surfaces: lifetimes, mutable references, generic parameters.

## Control Flow
The test exercises `if`/conditional branches, loops, early `return` paths, method or function calls, moves/assignments, borrows/reborrows.

## Dependencies
Explicit dependencies include `Box` allocation/ownership, `Vec`/vector allocation.

## Integration Points
Integrated with Rust UI compiletest as a Polonius/NLL comparison or targeted Polonius regression. Revision directives make the same source participate in multiple compile modes. Custom compile flags are part of the expected behavior.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Polonius and legacy borrow checking may intentionally diverge, so revisions and flags must stay aligned.

## Test/Build Signals
Compiletest directives: `@ ignore-compare-mode-polonius (explicit revisions)`; `@ revisions: polonius legacy`; `@ [polonius] compile-flags: -Z polonius=next`; `@ [legacy] compile-flags: -Z polonius=legacy`. Inline compiletest diagnostics include 4 error. Representative markers: L24: `//~^ ERROR cannot borrow `list.0.value` as mutable`; L27: `//~^ ERROR cannot borrow `list.0.next` as mutable`; L41: `//~^ ERROR cannot borrow `list.0.0.0.0.0.value` as mutable`; L44: `//~^ ERROR cannot borrow `list.0.0.0.0.0.next` as mutable`.
