# Research: sources/rust/tests/ui/dropck/explicit-implied-outlives.rs

## Purpose
This UI test targets drop check: outlives requirements, destructor ownership constraints, active borrows, and `Drop` impl well-formedness. The file-specific focus is `explicit-implied-outlives.rs` (explicit implied outlives).

## Important APIs/Data Structures
- Types/traits/unions: `DropMe`.
- Functions/methods: `drop`, `main`.
- Impl blocks of interest: `Drop for DropMe<'a, T> where T: 'a,`, `Drop for DropMe<'a, T> where 'static: 'a,`, `Drop for DropMe<'a, T> where T: 'static,`, `Drop for DropMe<'a, T> where 'a: 'static,`.
- Attributes/directives in code: `cfg`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.

## Dependencies
- imports `std::ops::Drop`.
- uses standard library APIs directly in the source.

## Integration Points
- Integrates trait solving, outlives inference, destructor-check analysis, variance/associated-type reasoning, and borrow-check diagnostics.

## Risks
- dropck tests are sensitive to solver changes and implied outlives reasoning.

## Test/Build Signals
- Compiletest directives visible in the source: `revisions: good1 good2 bad1 bad2`, `[good1] check-pass`, `[good2] check-pass`.
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- The source has 43 line(s), so review should focus on the local regression rather than broad project behavior.
