# Research: sources/rust/src/tools/clippy/clippy_lints/src/transmute/eager_transmute.rs

## Purpose
Implements `EAGER_TRANSMUTE`, detecting unsafe transmutes inside eager boolean APIs such as `cond.then_some(transmute(x))` when the condition appears to validate `x`.

## Important APIs/Data Structures
Helpers include `peel_parent_unsafe_blocks`, `range_fully_contained`, `binops_with_local`, and `is_local_with_projections`. The check compares source and destination layouts' largest niches.

## Control Flow
`check` finds the parent expression outside unsafe block wrappers, requires a bool `.then_some(arg)` call, verifies the transmuted expression is a local/projection referenced in the condition, and confirms the destination type has a stricter niche than the source. It then suggests changing `then_some(value)` to `then(|| value)`.

## Dependencies
Uses rustc HIR parent iteration, layout queries, ABI `WrappingRange`, Clippy expression equality, local-with-projection detection, and diagnostics with multipart suggestions.

## Integration Points
Called from the transmute dispatcher after other specific checks. It is a correctness lint because eager evaluation can create invalid values before the condition is applied.

## Risks
The condition analysis is heuristic: it does not prove the condition is sufficient, only that it references the transmuted local in range-like/binop checks. Layout query failures suppress linting.

## Test/Build Signals
Tests should cover `then_some`, `then`, nested unsafe blocks, locals with projections, range `.contains`, binary conditions, source/destination niche comparisons, and cases without a stricter target niche.
