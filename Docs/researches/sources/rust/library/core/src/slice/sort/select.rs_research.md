# Research: sources/rust/library/core/src/slice/sort/select.rs

## Purpose
Implements `slice::select_nth_unstable` support. It reorders a mutable slice so the requested index holds the element that would appear there in sorted order, with all lower elements to the left and greater-or-equal elements to the right.

## Important APIs/data structures
The entry point is `partition_at_index<T, F>(v, index, is_less) -> (&mut [T], &mut T, &mut [T])`. Helpers include `partition_at_index_loop`, `median_of_medians`, `median_of_ninthers`, `ninther`, `median_idx`, `min_index`, and `max_index`. `INSERTION_SORT_THRESHOLD` is 16.

## Control flow
The entry point checks bounds, skips ZSTs, fast-paths first and last indices by linear min/max search, then chooses either `median_of_medians` for `optimize_for_size` or introselect otherwise. The introselect loop small-sorts tiny sub-slices, limits bad pivot iterations to 16, picks a shared pivot, handles duplicate-heavy ancestor pivots, partitions with unstable quicksort's partition routine, and narrows to the side containing `index`. The deterministic fallback uses median of ninthers around the center and recursively selects.

## Dependencies
Uses `cfg_select`, `SizedTypeProperties`, `shared::pivot::choose_pivot`, `shared::smallsort::insertion_sort_shift_left`, and `unstable::quicksort::partition`.

## Integration points
Called by unstable partial sorting and public select APIs. Its partition contract depends on the same comparator semantics as sorting: a strict order is expected for meaningful results.

## Risks
Out-of-bounds `index` intentionally panics. Incorrect comparator behavior yields unspecified ordering. The deterministic fallback has intricate sampled-index arithmetic; threshold or fraction changes must avoid underflow and preserve O(n) fallback behavior.

## Test/build signals
No local tests appear here. Important build signals are `feature = "optimize_for_size"` switching algorithms and `T::IS_ZST` early return. Behavioral validation should cover first/last index, duplicate-heavy input, tiny slices, and adversarial pivot cases.
