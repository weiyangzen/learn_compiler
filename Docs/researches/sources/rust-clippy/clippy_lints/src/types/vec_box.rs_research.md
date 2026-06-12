# Research: sources/rust-clippy/clippy_lints/src/types/vec_box.rs

## Purpose
Implements `VEC_BOX`, warning on `Vec<Box<T>>` when `T` is sized and below the configured size threshold.

## Important APIs/Data Structures
`check` receives the HIR type, path, outer `DefId`, and `box_size_threshold`.

## Control Flow
The check recognizes `Vec`, extracts `Box<T>` and allocator arguments, lowers `T`, requires it to be sized and layout-queryable, compares size against threshold, validates allocator compatibility, and suggests `Vec<T>`.

## Dependencies
Uses diagnostic/lang item lookup, HIR generic args, `lower_ty`, layout queries, allocator lang item checks, snippets, and `span_lint_and_sugg`.

## Integration Points
Called from `types/mod.rs` during path type checks with config-provided threshold and API gating.

## Risks
Large boxed values may be intentionally boxed for move cost, so the threshold is important. Allocator-generic `Vec`/`Box` combinations are skipped unless compatibility is clear.

## Test/Build Signals
Test small and large inner types, unsized boxes, allocator variants, default/global allocator equivalence, generic escaping vars, and suggestion text.
