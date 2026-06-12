# Research: sources/rust/tests/ui/nll/polonius/storagedead-kills-loans.rs

## Purpose
Polonius/NLL borrow-checker UI regression test. Source comments identify this as: Whenever a `StorageDead` MIR statement destroys a value `x`, we should kill all loans of `x`. This is extracted from `rand 0.4.6`, is correctly accepted by NLL but was incorrectly rejected by Polonius because of these missing `killed` facts. It compares or targets Polonius-sensitive loan analysis where requested by directives.

## Important APIs/Data Structures
2 `fn` item(s): `fill`, `main`. lint attributes: `allow(dead_code)`. Key language surfaces: lifetimes, mutable references, associated types/constants, pattern destructuring.

## Control Flow
The test exercises `match` expressions, loops, early `return` paths, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include `std::{io, mem}`, `std::io::Read`, standard library paths.

## Integration Points
Integrated with Rust UI compiletest as a Polonius/NLL comparison or targeted Polonius regression. Revision directives make the same source participate in multiple compile modes. Custom compile flags are part of the expected behavior. The compile-only success path is intentional.

## Risks
Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression. Polonius and legacy borrow checking may intentionally diverge, so revisions and flags must stay aligned.

## Test/Build Signals
Compiletest directives: `@ ignore-compare-mode-polonius (explicit revisions)`; `@ revisions: polonius_next polonius`; `@ check-pass`; `@ [polonius_next] compile-flags: -Z polonius=next`; `@ [polonius] compile-flags: -Z polonius`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
