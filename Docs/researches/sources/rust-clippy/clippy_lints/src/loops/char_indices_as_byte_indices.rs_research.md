# Research: sources/rust-clippy/clippy_lints/src/loops/char_indices_as_byte_indices.rs

## Purpose
This loop submodule implements the `CHAR_INDICES_AS_BYTE_INDICES` check. It detects indexes produced by `.chars().enumerate()` that are later used as byte indexes into the same string.

## Important APIs/data structures
The main entry point is `check(cx, pat, iterable, body)`. `BYTE_INDEX_METHODS` lists string methods whose `usize` argument is a byte index, including `get`, `split_at`, `is_char_boundary`, and unchecked slice methods. `index_consumed_at` walks parent HIR nodes to find the consuming expression, skipping range and field wrappers.

## Control flow
The checker first verifies the loop iterable has the exact `.chars().enumerate()` shape by checking diagnostic items for `str_chars` and `enumerate_method`. It supports both destructured `(idx, _)` patterns and tuple bindings accessed as `.0`. It walks the loop body and, for each use of the index binding, identifies the parent expression that consumes the index. It then validates either a byte-index string method call or indexing expression against the original receiver using `eq_expr_value`.

## Dependencies
The file uses Clippy HIR visitors, diagnostic helpers, `MaybeDef`, `MaybeResPath`, `higher::Range`, and type checks for `str` and `String`. It depends on rustc HIR parent iteration and `LangItem::String`.

## Integration points
`loops/mod.rs` calls this checker for every for loop after other loop-specific checks. The emitted diagnostic points to the index use, notes the loop pattern and enumerate span, and suggests replacing `.chars().enumerate()` with `.char_indices()`.

## Risks
The checker only handles simple equality between the chars receiver and indexing target. It intentionally focuses on `str` byte-index APIs, so String methods taking mutable self are skipped. Complex aliasing or transformed receivers may be false negatives.

## Test/build signals
Tests should cover destructured and tuple-bound patterns, method and indexing consumers, range expressions such as `..idx`, same versus different string receivers, `String` and `str`, non-ASCII examples, and macro or span-context behavior.
