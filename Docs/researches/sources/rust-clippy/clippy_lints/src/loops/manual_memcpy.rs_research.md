# Research: sources/rust-clippy/clippy_lints/src/loops/manual_memcpy.rs

## Purpose
This submodule implements `MANUAL_MEMCPY`, detecting range-based loops that copy or clone elements from one slice-like container to another and suggesting `copy_from_slice` or `clone_from_slice`.

## Important APIs/data structures
The entry point is `check(cx, pat, arg, body, expr) -> bool`. It returns whether the lint fired so the outer pass can suppress overlapping range-loop lints. Key structures are `Start`, `StartKind`, `IndexExpr`, `Offset`, `OffsetSign`, and `MinifyingSugg`, which model the loop index, optional extra counters, and arithmetic offsets for slice ranges.

## Control flow
The checker requires a range loop with a single binding. It seeds possible index starts with the range variable, then adds explicit counters discovered by shared counter visitors. It extracts assignments from the loop body while ignoring allowed counter increments. Each assignment must be `dst[index] = src[index]` over slice-like containers, possibly with `.clone()` on the right side and simple offsets. It rejects cases where the loop index is used in the base expressions or source and destination are the same local. Matching assignments are transformed into slice ranges and joined into one suggestion block.

## Dependencies
The file depends on `higher::Range`, shared `IncrementVisitor` and `InitializeVisitor`, `Sugg`, source snippets, element-type detection for `Vec`, arrays, slices and references, copy-trait checks, and local usage analysis.

## Integration points
`loops/mod.rs` runs this first in the range-loop simplification cluster. When it returns true, `manual_slice_fill`, `needless_range_loop`, and `explicit_counter_loop` are skipped for that loop.

## Risks
The detection supports only simple index expressions: direct index, plus offset, or minus offset. Suggestion arithmetic is handcrafted and must preserve closed versus half-open range limits. Source and destination aliasing checks are local and conservative.

## Test/build signals
Tests should cover copy and clone element types, arrays, slices, vecs, offsets on either side, closed ranges, counters initialized outside the loop, multiple assignments, same source/destination rejection, loop index used in bases, and interaction with other range-loop lints.
