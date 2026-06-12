# Research: sources/rust/tests/ui/dropck/dropck-only-error-async.rs

## Purpose
This UI test targets drop check: outlives requirements, destructor ownership constraints, active borrows, and `Drop` impl well-formedness. The file-specific focus is `dropck-only-error-async.rs` (dropck only error async). It carries expected diagnostics such as `ERROR the trait bound `User: AuthUser` is not satisfied [E0277]`.

## Important APIs/Data Structures
- Types/traits/unions: `AuthUser`, `AuthnBackend`, `AuthSession`, `Authz`, `Query`, `Id`, `User`, `Output`.
- Functions/methods: `run`, `run_query`, `main`.
- Expected diagnostics: `ERROR the trait bound `User: AuthUser` is not satisfied [E0277]`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates trait solving, outlives inference, destructor-check analysis, variance/associated-type reasoning, and borrow-check diagnostics.
- Edition annotations make the result sensitive to edition-specific gates or lint defaults.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- dropck tests are sensitive to solver changes and implied outlives reasoning.

## Test/Build Signals
- Compiletest directives visible in the source: `edition:2018`.
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 37 line(s), so review should focus on the local regression rather than broad project behavior.
