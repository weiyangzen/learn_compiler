# Research: sources/rust/library/core/src/slice/sort/stable/drift.rs

## Purpose
Implements driftsort's top-level stable sorting loop, combining adaptive bottom-up merging with top-down stable quicksort. It detects existing runs, uses powersort-style merge scheduling, and delays sorting some logical runs when profitable.

## Important APIs/data structures
`sort<T, F>(v, scratch, eager_sort, is_less)` is the entry point. Helpers include `merge_tree_scale_factor`, `merge_tree_depth`, `sqrt_approx`, `logical_merge`, `create_run`, and `stable_quicksort`. `DriftsortRun(usize)` packs run length and sorted/unsorted status.

## Control flow
The algorithm scans left to right, creating sorted or unsorted logical runs. It computes desired merge depths using scaled midpoint bit differences, keeps a stack of runs/depths, and merges while prior nodes should be deeper than the upcoming node. `logical_merge` sorts unsorted runs with stable quicksort only when needed, then physically merges sorted runs. At the end, any remaining unsorted full run is quicksorted.

## Dependencies
Uses `MaybeUninit`, `cmp`, `intrinsics`, `find_existing_run`, stable `merge`, stable `quicksort`, and small-sort thresholds.

## Integration points
Called by `stable::sort` as the main non-size-optimized stable algorithm and by stable quicksort as its fallback in eager mode.

## Risks
Run-stack invariants and scratch-size assumptions are critical. The merge tree stack uses uninitialized arrays with manual length tracking. `merge_tree_scale_factor` only supports pointer widths up to 64 bits. Changes to run-length policy must stay aligned with scratch allocation in stable `mod.rs`.

## Test/build signals
No local tests. Important signals are target-pointer-width gating from the parent module and comments promising N - 1 comparisons for fully ascending/descending inputs. Tests should cover sorted, reverse, nearly sorted, random, low-cardinality, and scratch-boundary inputs.
