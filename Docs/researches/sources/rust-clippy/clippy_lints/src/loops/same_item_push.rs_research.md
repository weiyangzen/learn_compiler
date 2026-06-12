# Research: sources/rust-clippy/clippy_lints/src/loops/same_item_push.rs

## Purpose
This submodule implements `SAME_ITEM_PUSH`, detecting loops that repeatedly push the same cloneable literal or constant value into a `Vec`.

## Important APIs/data structures
The entry point is `check(cx, pat, arg, body, expr, msrv)`. `SameItemPushVisitor` records whether the body contains nondeterministic control flow, multiple push statements, the single detected vector push, and locals used in the body. `get_vec_push` recognizes `Vec::push` statements.

## Control flow
The checker only considers loops with wildcard patterns, since the loop item count matters but the item is not used. The visitor walks the body, rejecting bodies with `loop`, `match`, `if`, multiple pushes, or use of the vector being pushed into. If it finds one `Vec::push`, the checker verifies the vector element type implements `Clone` and that the pushed item is a literal, constant, or immutable local initialized from a literal or constant. The diagnostic suggests `vec![item; SIZE]` and either `repeat_n` or `resize` depending on MSRV.

## Dependencies
The module depends on HIR visitors, diagnostic item type checks for `Vec`, trait implementation checks, MSRV for `repeat_n`, `std_or_core`, source snippets with syntax context, and rustc resolution of locals and constants.

## Integration points
`loops/mod.rs` calls this for every for loop after single-element and range-bound checks. It emits help text rather than a full replacement because loop count extraction is not performed here.

## Risks
The heuristic is intentionally narrow to avoid duplicating side effects or changing control flow. It only handles wildcard loop patterns and simple pushed values. The `SIZE` and `NEW_SIZE` placeholders require manual user interpretation.

## Test/build signals
Tests should cover literals, constants, immutable locals, mutable locals, non-Clone element types, multiple pushes, conditionals, vector used in the body, non-wild patterns, MSRV-dependent `repeat_n`, and non-Vec `push` methods.
