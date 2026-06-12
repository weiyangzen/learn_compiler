# Research: sources/rust/tests/ui/dropck/dropck-union.rs

## Purpose
This UI test targets drop check: outlives requirements, destructor ownership constraints, active borrows, and `Drop` impl well-formedness. The file-specific focus is `dropck-union.rs` (dropck union). It carries expected diagnostics such as `ERROR: `v` does not live long enough`.

## Important APIs/Data Structures
- Types/traits/unions: `Wrap`, `C`, `Target`.
- Functions/methods: `drop`, `new`, `deref`, `main`.
- Impl blocks of interest: `Drop for Wrap<T>`, `Wrap<T>`, `Deref for Wrap<T>`, `Drop for C<'a>`.
- Attributes/directives in code: `inline`.
- Expected diagnostics: `ERROR: `v` does not live long enough`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.
- The file contains 2 `unsafe` occurrence(s), usually around raw pointers, unsafe impls, extern blocks, or low-level compiler regression setup.

## Dependencies
- imports `std::cell::Cell`, `std::ops::Deref`, `std::mem::ManuallyDrop`.
- uses standard library APIs directly in the source.

## Integration Points
- Integrates trait solving, outlives inference, destructor-check analysis, variance/associated-type reasoning, and borrow-check diagnostics.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unsafe, raw-pointer, or extern setup must stay minimal so failures continue to reflect compiler behavior rather than accidental undefined behavior.
- dropck tests are sensitive to solver changes and implied outlives reasoning.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 38 line(s), so review should focus on the local regression rather than broad project behavior.
