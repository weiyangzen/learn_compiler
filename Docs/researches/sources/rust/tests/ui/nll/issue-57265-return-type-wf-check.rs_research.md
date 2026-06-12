# Research: sources/rust/tests/ui/nll/issue-57265-return-type-wf-check.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: S<&'a T> is in the return type, so we get an implied bound &'a T: 'static

## Important APIs/Data Structures
1 `struct` item(s): `S`; 2 `fn` item(s): `foo`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters, pattern destructuring.

## Control Flow
The test exercises loops, early `return` paths, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, trait object/projection forms, const/static evaluation.

## Dependencies
Explicit dependencies include `std::any::Any`, standard library paths, `Box` allocation/ownership.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L21: `//~^ ERROR temporary value dropped while borrowed`.
