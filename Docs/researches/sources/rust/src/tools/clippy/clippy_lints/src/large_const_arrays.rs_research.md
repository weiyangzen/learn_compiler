# Research: sources/rust/src/tools/clippy/clippy_lints/src/large_const_arrays.rs

## Purpose
This file implements `LARGE_CONST_ARRAYS`, a performance lint that reports large non-generic const arrays and suggests making them `static`. The rationale is that const values are inlined at each use, while statics have one fixed memory location.

## Important APIs/Data Structures
The pass is `LargeConstArrays`, configured by `Conf::array_size_threshold`. It inspects `ItemKind::Const`, type information for `ty::Array`, normalized array length constants, and layout sizes from `LayoutOf`.

## Control Flow
`check_item` filters to const items without generics or where-clause predicates and skips macro expansions. It retrieves the const type, confirms it is an array, normalizes the array length, computes element size, and compares `element_count * element_size` against the configured threshold using widened integer arithmetic. For oversized arrays it builds a span covering the `const` keyword before the identifier and suggests replacing it with `static`.

## Dependencies
The file depends on rustc type queries, const normalization, target-usize conversion, layout calculation, HIR item metadata, and Clippy diagnostics. Span arithmetic uses `BytePos` because the suggestion targets the keyword rather than the whole item.

## Integration Points
`lib.rs` declares `mod large_const_arrays;` and registers `LargeConstArrays::new(conf)` as a late pass. Configuration is supplied by the shared Clippy `Conf`.

## Risks
Generic const items are skipped because statics cannot have generics. Layout or const-evaluation failures prevent linting. The `const` keyword span calculation assumes ordinary syntax and is protected by the macro-expansion filter.

## Test/Build Signals
Tests should cover arrays above and below the threshold, element-size multiplication, generic const items, where clauses, macro-expanded consts, and the exact `const` to `static` suggestion. Build signals include successful layout queries for array element types.
