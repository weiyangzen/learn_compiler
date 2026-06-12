# Research: sources/rust/tests/ui/dropck/reservation.rs

## Purpose
This UI test targets drop check: outlives requirements, destructor ownership constraints, active borrows, and `Drop` impl well-formedness. The file-specific focus is `reservation.rs` (reservation). It carries expected diagnostics such as `ERROR reservation `Drop` impls are not supported`.

## Important APIs/Data Structures
- Types/traits/unions: `ReservedDrop`.
- Functions/methods: `drop`, `main`.
- Impl blocks of interest: `Drop for ReservedDrop`.
- Feature gates: `rustc_attrs`.
- Attributes/directives in code: `rustc_reservation_impl`.
- Expected diagnostics: `ERROR reservation `Drop` impls are not supported`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- requires feature gates `rustc_attrs`.

## Integration Points
- Integrates trait solving, outlives inference, destructor-check analysis, variance/associated-type reasoning, and borrow-check diagnostics.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- dropck tests are sensitive to solver changes and implied outlives reasoning.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 10 line(s), so review should focus on the local regression rather than broad project behavior.
