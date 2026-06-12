# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/char_indices_as_byte_indices.rs

## Purpose
This loop helper implements the check behind `CHAR_INDICES_AS_BYTE_INDICES`. It reports using indices from `.chars().enumerate()` as byte indices into the same string, recommending `.char_indices()` instead.

## Important APIs/Data Structures
The helper exposes `check(cx, pat, iterable, body)` to the parent `loops` module. `BYTE_INDEX_METHODS` lists string methods whose `usize` argument is a byte index. `index_consumed_at` walks parent HIR nodes to find the expression that consumes an index, skipping range and field nodes.

## Control Flow
The check first recognizes `string.chars().enumerate()`. It extracts the index binding from either a tuple pattern `(idx, _)` or a tuple binding later accessed as `.0`. It scans the loop body for uses of that binding. For each use, it finds the consuming expression and reports if the index is passed to a byte-index string method or used to index the same string expression. The diagnostic notes the enumerate source and suggests replacing `.chars().enumerate()` with `.char_indices()`.

## Dependencies
Dependencies include the parent `loops` lint constants, HIR pattern/expression traversal, type checks for `str`/`String`, expression value equality, diagnostic item matching for `str::chars` and `Iterator::enumerate`, and multipart diagnostics.

## Integration Points
The file is a submodule helper called from the aggregate `loops` pass. It does not register a lint pass directly; it emits through `CHAR_INDICES_AS_BYTE_INDICES`.

## Risks
The analysis depends on expression equality to prove the same string is indexed. It covers common patterns but may miss aliases, destructuring variants, or indirect uses. The replacement suggestion is maybe-incorrect because callers may have intended character positions for non-byte use.

## Test/Build Signals
Tests should cover tuple destructuring, tuple `.0` access, byte-index methods, indexing syntax, ranges passed to `get`, different string expressions, `String` and `str`, and safe uses that should not lint. Build signals are correct integration with the parent loops pass.
