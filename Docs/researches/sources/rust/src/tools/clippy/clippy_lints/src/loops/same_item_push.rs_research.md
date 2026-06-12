# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/same_item_push.rs

## Purpose
This file implements `SAME_ITEM_PUSH`, detecting `for _ in ...` loops that repeatedly push the same constant/cloneable item into a `Vec`.

## Important APIs/Data Structures
The entry point is `check(cx, pat, _, body, _, msrv)`. `SameItemPushVisitor` records whether the loop body has nondeterministic control flow, multiple pushes, the single vector push, and locals used elsewhere.

## Control Flow
The lint only applies to wildcard loop patterns. The visitor walks the body, rejects loops containing nested loops/matches/ifs, rejects multiple pushes, and records a single `Vec::push` statement. It then checks that the pushed element type implements `Clone`, the vector itself is not otherwise used, and the pushed item is a literal, const, or immutable local initialized from a literal/const. Diagnostics suggest `vec![item; SIZE]` and either `repeat_n` or `resize` depending on MSRV.

## Dependencies
It uses HIR visitor traversal, Vec diagnostic-item type checks, `implements_trait`, `std_or_core`, MSRV `REPEAT_N`, and snippet-with-context utilities.

## Integration Points
Called by `Loops::check_for_loop` for all for loops. It reports `SAME_ITEM_PUSH` from `loops/mod.rs`.

## Risks
The check intentionally rejects conditional bodies and non-constant pushed expressions. It does not compute the actual loop count, so diagnostics use placeholders like `SIZE` and `NEW_SIZE`.

## Test/Build Signals
Tests should include literal pushes, const pushes, immutable local pushes, mutable/local nonconstant rejections, multiple pushes, conditional push bodies, non-Vec push methods, non-Clone element types, and MSRV-dependent help text.
