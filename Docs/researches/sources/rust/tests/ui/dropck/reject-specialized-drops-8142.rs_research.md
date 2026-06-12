# Research: sources/rust/tests/ui/dropck/reject-specialized-drops-8142.rs

## Purpose
This UI test targets drop check: outlives requirements, destructor ownership constraints, active borrows, and `Drop` impl well-formedness. The file-specific focus is `reject-specialized-drops-8142.rs` (reject specialized drops 8142). It carries expected diagnostics such as `ERROR `Drop` impl requires `'adds_bnd: 'al``, `ERROR `Drop` impls cannot be specialized`, `ERROR `Drop` impl requires `AddsBnd: Bound``.

## Important APIs/Data Structures
- Types/traits/unions: `Bound`, `K`, `L`, `M`, `N`, `O`, `P`, `Q`, `R`, `S`, `T`, `U`, plus 7 more.
- Functions/methods: `foo`, `drop`, `main`.
- Impl blocks of interest: `Drop for K<'al, 'adds_bnd>`, `Drop for L<'al, 'adds_bnd> where 'adds_bnd: 'al,`, `Drop for M<'ml>`, `Drop for N<'static>`, `Drop for O<COkNoBound>`, `Drop for P<i8>`, `Drop for Q<AddsBnd>`, `Drop for R<AddsRBnd>`, `Drop for S<Bs>`, `Drop for T<'t, Bt>`, plus 8 more.
- Expected diagnostics: `ERROR `Drop` impl requires `'adds_bnd: 'al``, `ERROR `Drop` impls cannot be specialized`, `ERROR `Drop` impl requires `AddsBnd: Bound``.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 3 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates trait solving, outlives inference, destructor-check analysis, variance/associated-type reasoning, and borrow-check diagnostics.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unsafe, raw-pointer, or extern setup must stay minimal so failures continue to reflect compiler behavior rather than accidental undefined behavior.
- dropck tests are sensitive to solver changes and implied outlives reasoning.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 3 marker(s) are present.
- The source has 145 line(s), so review should focus on the local regression rather than broad project behavior.
