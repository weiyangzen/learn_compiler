# Research: sources/rust/tests/ui/nll/polonius/flow-sensitive-invariance.rs

## Purpose
Polonius/NLL borrow-checker UI regression test. Source comments identify this as: An example (from @steffahn) of reachability as an approximation of liveness where the polonius alpha analysis shows the same imprecision as NLLs, unlike the datalog implementation. It compares or targets Polonius-sensitive loan analysis where requested by directives.

## Important APIs/Data Structures
1 `struct` item(s): `Invariant`; 4 `fn` item(s): `create_invariant`, `use_it`, `use_it_but_its_the_same_region`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises `if`/conditional branches, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include `std::cell::Cell`, standard library paths.

## Integration Points
Integrated with Rust UI compiletest as a Polonius/NLL comparison or targeted Polonius regression. Revision directives make the same source participate in multiple compile modes. Custom compile flags are part of the expected behavior. The compile-only success path is intentional.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Polonius and legacy borrow checking may intentionally diverge, so revisions and flags must stay aligned.

## Test/Build Signals
Compiletest directives: `@ ignore-compare-mode-polonius (explicit revisions)`; `@ revisions: nll polonius legacy`; `@ [polonius] compile-flags: -Z polonius=next`; `@ [legacy] check-pass`; `@ [legacy] compile-flags: -Z polonius=legacy`. Inline compiletest diagnostics include 4 error. Representative markers: L21: `//[nll]~^ ERROR lifetime may not live long enough`; L22: `//[nll]~| ERROR lifetime may not live long enough`; L23: `//[polonius]~^^^ ERROR lifetime may not live long enough`; L24: `//[polonius]~| ERROR lifetime may not live long enough`.
