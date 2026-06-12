# Research: sources/rust/tests/ui/dropck/transitive-outlives-2.rs

## Purpose
This UI test targets drop check: outlives requirements, destructor ownership constraints, active borrows, and `Drop` impl well-formedness. The file-specific focus is `transitive-outlives-2.rs` (transitive outlives 2).

## Important APIs/Data Structures
- Types/traits/unions: `DropMe`.
- Functions/methods: `drop`, `main`.
- Impl blocks of interest: `Drop for DropMe<'a, 'b, 'c>`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.

## Dependencies
- imports `std::marker::PhantomData`, `std::ops::Drop`.
- uses standard library APIs directly in the source.

## Integration Points
- Integrates trait solving, outlives inference, destructor-check analysis, variance/associated-type reasoning, and borrow-check diagnostics.

## Risks
- dropck tests are sensitive to solver changes and implied outlives reasoning.

## Test/Build Signals
- Compiletest directives visible in the source: `check-pass`.
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- The source has 18 line(s), so review should focus on the local regression rather than broad project behavior.
