# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/diagnostics/match_check/pat_util.rs

## Purpose
`pat_util.rs` provides a small iterator adapter for tuple and tuple-struct patterns that contain a rest pattern. It maps the compact list of written subpatterns onto the full field index space.

## Important APIs/Data Structures
- `EnumerateAndAdjust<I>` wraps an enumerated iterator and shifts indices after a gap.
- `EnumerateAndAdjustIterator` adds `enumerate_and_adjust(expected_len, gap_pos)` to exact-size iterators.
- `gap_pos` identifies where the omitted fields begin, and `gap_len` is the number of omitted fields.

## Control Flow
The adapter enumerates the original iterator. For each item, indices before the gap are returned unchanged, and indices at or after the gap are shifted by `gap_len`. Without a gap, `gap_pos` defaults to `expected_len`, so indices are unchanged.

`gap_len` is computed as `expected_len - actual_len`, where `actual_len` is the number of written pattern elements.

## Dependencies
- Uses only `std::iter::Enumerate`.
- `match_check.rs` uses this helper in tuple-pattern lowering to assign each subpattern to the correct `LocalFieldId`.

## Integration Points
- Tuple and tuple-struct rest patterns such as `(a, .., z)` rely on this adapter to align written subpatterns with inferred field positions.
- The adapter preserves the underlying iterator size hint because it does not insert omitted elements; it only adjusts yielded indices.

## Risks
- Callers must ensure `expected_len >= actual_len`; otherwise `expected_len - actual_len` will underflow.
- The adapter does not validate that `gap_pos` is within the written pattern list.
- It does not yield placeholders for omitted fields, so consumers must separately treat missing fields as wildcards when needed.

## Test/Build Signals
- Build success confirms the helper remains compatible with exact-size iterators used by pattern lowering.
- Good tests should cover no gap, gap at beginning, gap in middle, gap at end, and single-element tuple-like patterns.
