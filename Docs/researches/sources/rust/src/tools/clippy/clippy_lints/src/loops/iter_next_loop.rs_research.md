# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/iter_next_loop.rs

## Purpose
This file implements the `ITER_NEXT_LOOP` detector. It warns when a `for` loop iterates over `iterator.next()`, which is an `Option` and therefore iterates zero or one item rather than the original iterator.

## Important APIs/Data Structures
The public entry is `check(cx, arg)`. It receives the `for` loop argument expression and uses `cx.ty_based_def(arg).opt_parent(cx).is_diag_item(cx, sym::Iterator)` to confirm the method is `Iterator::next`.

## Control Flow
The caller has already identified a `for` loop whose argument is a no-argument method call named `next`. This function verifies that the type-based method definition belongs to the `Iterator` diagnostic item. If so, it emits a direct lint on the argument span.

## Dependencies
It depends on `clippy_utils::res::{MaybeDef, MaybeTypeckRes}` for diagnostic-item resolution, `span_lint` for reporting, and Rust HIR/lint context types.

## Integration Points
`loops/mod.rs` calls this from `check_for_loop_arg` when the loop argument is a method call named `next`. The lint constant is declared in `loops/mod.rs`.

## Risks
The check is intentionally narrow. It does not suggest a rewrite, so it avoids many applicability risks. False negatives are possible if method resolution cannot identify the iterator parent.

## Test/Build Signals
Useful tests include `for x in iter.next()`, unrelated `next` methods, macro-expanded expressions, and custom iterator implementations. Build health depends on diagnostic item names and `ty_based_def` behavior.
