# Research: sources/rust/tests/ui/dropck/coroutine-liveness-2.rs

## Purpose
This UI test targets drop check: outlives requirements, destructor ownership constraints, active borrows, and `Drop` impl well-formedness. The file-specific focus is `coroutine-liveness-2.rs` (coroutine liveness 2).

## Important APIs/Data Structures
- Functions/methods: `main`, `read`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.

## Dependencies
- imports `std::future`.
- uses standard library APIs directly in the source.

## Integration Points
- Integrates trait solving, outlives inference, destructor-check analysis, variance/associated-type reasoning, and borrow-check diagnostics.
- Edition annotations make the result sensitive to edition-specific gates or lint defaults.

## Risks
- dropck tests are sensitive to solver changes and implied outlives reasoning.

## Test/Build Signals
- Compiletest directives visible in the source: `check-pass`, `edition: 2021`.
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- The source has 23 line(s), so review should focus on the local regression rather than broad project behavior.
