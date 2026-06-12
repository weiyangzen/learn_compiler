# Research: sources/rust/src/tools/clippy/clippy_lints/src/implicit_saturating_add.rs

## Purpose
This file implements `IMPLICIT_SATURATING_ADD`, detecting the pattern `if x != MAX { x += 1 }` or `if x < MAX { x += 1 }` and suggesting `x = x.saturating_add(1)`.

## Important APIs/Data Structures
`ImplicitSaturatingAdd` is a `LateLintPass`. `get_int_max` maps integral types to their maximum value. `get_const` evaluates either side of a binary condition and normalizes the operator with `invert_op`.

## Control Flow
`check_expr` matches an `if` without `else`, extracts a constant comparison, requires `!=` or `<`, requires a single then expression that is `target += 1`, verifies the constant equals the target type's maximum, and checks syntax contexts and target equality. It emits a machine-applicable replacement, wrapping in braces when the if is itself an else branch.

## Dependencies
The module depends on constant evaluation, typed integer kind inspection, HIR block/statement matching, `SpanlessEq`, parent expression lookup, and source snippets.

## Integration Points
This standalone late lint complements `implicit_saturating_sub.rs` for manual saturating arithmetic patterns.

## Risks
The lint only recognizes literal unsuffixed `1` and simple assignment-op forms. It avoids mismatched hygiene contexts but may miss semantically equivalent forms such as `x = x + 1`, suffixed one literals, or helper constants.

## Test/Build Signals
Tests should cover all integer types, `!= MAX`, `< MAX`, reversed comparisons, else-branch nesting, macro spans, non-one increments, nonmatching targets, and signed/unsigned max constants.
