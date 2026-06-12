# Research: sources/rust/tests/ui/dropck/dropck-eyepatch-implies-unsafe-impl.rs

## Purpose
This UI test targets drop check: outlives requirements, destructor ownership constraints, active borrows, and `Drop` impl well-formedness. The file-specific focus is `dropck-eyepatch-implies-unsafe-impl.rs` (dropck eyepatch implies unsafe impl). It carries expected diagnostics such as `ERROR requires an `unsafe impl` declaration due to `#[may_dangle]` attribute`.

## Important APIs/Data Structures
- Types/traits/unions: `Dt`, `Dr`, `Pt`, `Pr`, `St`, `Sr`.
- Functions/methods: `drop`, `main`.
- Impl blocks of interest: `Drop for Dt<A>`, `Drop for Dr<'a, B>`, `Drop for Pt<A, B>`, `Drop for Pr<'a, 'b, B>`.
- Feature gates: `dropck_eyepatch`.
- Attributes/directives in code: `may_dangle`.
- Expected diagnostics: `ERROR requires an `unsafe impl` declaration due to `#[may_dangle]` attribute`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- imports `std::fmt`.
- requires feature gates `dropck_eyepatch`.
- uses standard library APIs directly in the source.

## Integration Points
- Integrates trait solving, outlives inference, destructor-check analysis, variance/associated-type reasoning, and borrow-check diagnostics.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- dropck tests are sensitive to solver changes and implied outlives reasoning.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 35 line(s), so review should focus on the local regression rather than broad project behavior.
