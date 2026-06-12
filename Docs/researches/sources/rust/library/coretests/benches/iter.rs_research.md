# Research: sources/rust/library/coretests/benches/iter.rs

## Purpose

Provides a broad benchmark suite for core iterator adapters, specialization paths, comparison methods, chunk extraction, and internal iteration.

## Important APIs and Data Structures

Important APIs include `Iterator` adapters, `Borrow`, `Wrapping`, `Range`, helpers `scatter`, `copy_zip`, `add_zip`, `for_each_loop`, `for_each_fold`, and the `bench_sums!` macro. It also directly exercises internal `__iterator_get_unchecked` on a trusted-random-access adapter chain.

## Control Flow

Early benches run targeted pipelines such as `rposition`, `skip_while`, `max_by_key`, `step_by`, and `zip`. The `bench_sums!` macro emits by-value and by-reference sum variants for many adapters. Later benches compare skip/zip ordering, filter counts, lexicographic comparisons, trusted random access, `next_chunk`, `array_chunks`, and filter/filter_map chunk extraction.

## Dependencies

Depends on core iterator traits, numeric wrapping, range types, `test::{Bencher, black_box}`, and unstable iterator internals available to the benchmark crate.

## Integration Points

Loaded directly by `benches/lib.rs`. It is a performance sentinel for many iterator optimizations in core and for adapter combinations that are expected to fuse or specialize well.

## Risks

Some benches rely on unstable internal APIs and exact adapter specialization behavior. Large fixed ranges can be optimized aggressively, so `black_box` placement is important for validity.

## Test and Build Signals

Build signal is successful compilation of unstable iterator APIs under the benchmark crate. Runtime signals include per-adapter benchmark names and assertion checks in the skip/zip comparison benches.
