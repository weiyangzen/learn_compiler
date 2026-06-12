# Research: sources/rust-clippy/clippy_lints/src/loops/iter_next_loop.rs

## Purpose
This file implements `ITER_NEXT_LOOP`, warning when a for loop iterates over `iterator.next()`. Since `next()` returns an `Option`, the loop runs zero or one times and is usually a bug.

## Important APIs/data structures
The entry point is `check(cx, arg)`. It uses type-based resolution on the for-loop argument to confirm the method belongs to the `Iterator` diagnostic item.

## Control flow
The checker receives the whole method-call expression for a loop argument named `next`. It resolves the method parent. If the parent is `Iterator`, it emits a simple span lint on the argument.

## Dependencies
The module depends on `span_lint`, `MaybeDef`, `MaybeTypeckRes`, rustc HIR expressions, and `sym::Iterator`.

## Integration points
`loops/mod.rs` calls this from `check_for_loop_arg` for zero-argument method calls named `next`. Name filtering happens before this file, while trait ownership validation happens inside this file.

## Risks
The lint is narrow and intentionally does not suggest a replacement because the intended code may be `if let`, `while let`, or direct iteration. It relies on type-based method resolution to avoid false positives for unrelated `next` methods.

## Test/build signals
Tests should cover `for x in iter.next()`, unrelated `next` methods, macro spans, and cases where `Option` iteration is intentional but still linted as suspicious.
