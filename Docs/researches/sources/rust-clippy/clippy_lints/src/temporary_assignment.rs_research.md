# Research: sources/rust-clippy/clippy_lints/src/temporary_assignment.rs

## Purpose
Implements the `TEMPORARY_ASSIGNMENT` complexity lint. It reports assignments into fields or indexes of temporary tuple/struct values, such as `(0, 0).0 = 1`.

## Important APIs/Data Structures
`TemporaryAssignment` is a late lint. The helper `is_temporary` recognizes tuple and struct expression bases.

## Control Flow
`check_expr` matches assignments, walks from the assignment target through nested field/index expressions to find the base expression, and lints if that base is a tuple or struct literal and has no compiler adjustment.

## Dependencies
The lint depends on HIR expression kinds and Clippy's `is_adjusted` helper. Diagnostics use `span_lint` with no fix suggestion.

## Integration Points
It runs after type checking so adjustment information is available. The adjustment guard avoids linting cases where compiler adjustments indicate a different semantic shape than a plain temporary assignment.

## Risks
The lint is intentionally narrow and does not attempt to rewrite the construction into an initialized value. It may miss temporaries hidden by blocks or function calls, but those are less clearly actionable.

## Test/Build Signals
No inline tests are present. UI tests should cover tuple/struct field assignment, indexing into temporary bases, adjusted expressions, and non-temporary lvalues.
