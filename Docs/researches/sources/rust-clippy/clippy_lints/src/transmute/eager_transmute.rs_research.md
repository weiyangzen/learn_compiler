# Research: sources/rust-clippy/clippy_lints/src/transmute/eager_transmute.rs

## Purpose
Implements the helper for the `EAGER_TRANSMUTE` correctness lint. It detects unsafe transmutes passed to eager boolean APIs such as `condition.then_some(transmute(x))`, where the transmute is evaluated even when the condition is false.

## Important APIs/Data Structures
Key helpers are `peel_parent_unsafe_blocks`, `range_fully_contained`, `binops_with_local`, and `is_local_with_projections`. The exported `check` receives the transmute expression, transmuted argument, source type, and destination type.

## Control Flow
`check` climbs past parent unsafe block wrappers to find a containing `.then_some(arg)` call. It requires a boolean receiver, a transmutable expression that is a local path with projections, and a condition expression that syntactically references the same local through binary operations or range `.contains`. It then compares source and target layouts: the lint only fires when the target type has a stricter/larger niche constraint than the source. The suggestion changes `then_some(value)` to `then(|| value)`.

## Dependencies
The helper depends on HIR parent iteration, type layouts and niches, `eq_expr_value`, local path/projection recognition, range lang items, `then_some` symbol matching, and multipart diagnostic suggestions.

## Integration Points
It is called late in the parent transmute dispatch after more specific transmute lints. It relies on the surrounding unsafe block shape commonly produced around `transmute`.

## Risks
The local-condition analysis is heuristic and can miss validation hidden in helper functions or variables. The layout/niche comparison is critical to avoid warning on harmless eager transmutes. The suggestion is `MaybeIncorrect` because changing to lazy evaluation can affect captures and type inference.

## Test/Build Signals
No inline tests are present. UI tests should cover `then_some`, range checks, compound comparisons, projections, target types with and without niches, unsafe block wrapping, and nonlocal validation expressions.
