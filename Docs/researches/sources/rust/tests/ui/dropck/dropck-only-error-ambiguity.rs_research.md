# Research: sources/rust/tests/ui/dropck/dropck-only-error-ambiguity.rs

## Purpose
This UI test targets drop check: outlives requirements, destructor ownership constraints, active borrows, and `Drop` impl well-formedness. The file-specific focus is `dropck-only-error-ambiguity.rs` (dropck only error ambiguity). It carries expected diagnostics such as `ERROR type annotations needed`.

## Important APIs/Data Structures
- Types/traits/unions: `Foo`, `Bar`.
- Functions/methods: `MOVES_SELF`, `main`.
- Impl blocks of interest: `Bar<'_, T> where T: Clone, [T]: Foo,`.
- Expected diagnostics: `ERROR type annotations needed`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- uses standard library APIs directly in the source.

## Integration Points
- Integrates trait solving, outlives inference, destructor-check analysis, variance/associated-type reasoning, and borrow-check diagnostics.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- dropck tests are sensitive to solver changes and implied outlives reasoning.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 23 line(s), so review should focus on the local regression rather than broad project behavior.
