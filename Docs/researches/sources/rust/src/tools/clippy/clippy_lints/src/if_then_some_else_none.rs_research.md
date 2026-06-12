# Research: sources/rust/src/tools/clippy/clippy_lints/src/if_then_some_else_none.rs

## Purpose
This file implements `IF_THEN_SOME_ELSE_NONE`, suggesting `bool::then` or `bool::then_some` for `if cond { Some(value) } else { None }` patterns.

## Important APIs/Data Structures
`IfThenSomeElseNone` stores `Msrv`. The lint uses helpers such as `higher::If`, `as_some_expr`, `is_none_expr`, `switch_to_eager_eval`, `expr_adjustment_requires_coercion`, and `Sugg` to select and build the replacement.

## Control Flow
`check_expr` recognizes non-expanded `if` expressions whose then block ends with `Some(arg)` and whose else expression is `None`. It skips else-if clauses, const contexts, MSRVs before `bool::then`, and then blocks containing `return` or `yield`. It chooses `then_some` when eager evaluation is appropriate and MSRV supports it; otherwise it uses `then` with a closure. The suggestion preserves existing statements in the then block by moving them inside the closure body when needed.

## Dependencies
The module depends on Clippy MSRV constants, eager/lazy evaluation heuristics, HIR visitors, source snippet utilities, and rustc expression adjustment information.

## Integration Points
This standalone late lint pass integrates with Clippy configuration through MSRV. It uses diagnostics only when it can produce a semantically plausible replacement and avoids coercion-sensitive cases.

## Risks
Choosing between eager and lazy evaluation is semantic risk, especially when the `Some` argument has side effects or cost. The code avoids const contexts and coercion-requiring adjustments, but complex type coercions or macro spans can still prevent safe suggestions.

## Test/Build Signals
Tests should cover simple values, side-effectful blocks, MSRV before/after `then_some`, const contexts, `return`/`yield` in then blocks, coercion cases, macro-generated `Some`/`None`, and else-if suppression.
