# Research: sources/rust-clippy/clippy_lints/src/loops/manual_find.rs

## Purpose
This submodule implements `MANUAL_FIND`, detecting a for loop that returns `Some(item)` when a condition matches and then returns `None`, which can be expressed with `Iterator::find`.

## Important APIs/data structures
The entry point is `check(cx, pat, arg, body, span, expr)`. Helper `get_binding` ensures the loop pattern has exactly one by-value binding. `last_stmt_and_ret` verifies that the loop is immediately followed by a `None` return in a function body.

## Control flow
The checker peels block wrappers from the loop body and looks for `if cond { return Some(binding); }` with no else branch. It rejects conditions containing return, break, continue, or macros. It then finds the following `None` return and builds an iterator snippet. Nontrivial loop patterns may receive an initial `.map`. Copy element types get `.find(|&x| cond)` style suggestions, while non-Copy types use a more tentative closure and emit a note about possible dereferencing. Type adjustments on the returned value add a final `.map(|v| v as _)`.

## Dependencies
It depends on Clippy helpers for `as_some_expr`, block peeling, iterator snippet construction, source snippets, trait implementation checks, and HIR parent traversal.

## Integration points
`loops/mod.rs` calls this for each for loop. It can overlap conceptually with other loop simplification lints, so it performs strict structural matching before emitting.

## Risks
The lint currently handles a specific function-return pattern and does not detect assignments or accumulator forms. Suggestions for non-Copy values are `MaybeIncorrect`. Complex patterns require mapping and may need manual cleanup.

## Test/build signals
Tests should cover direct bindings, reference bindings, tuple patterns requiring `.map`, Copy and non-Copy items, conditions with control-flow macros, missing final `None`, semicolon and tail-expression returns, and adjustment casts.
