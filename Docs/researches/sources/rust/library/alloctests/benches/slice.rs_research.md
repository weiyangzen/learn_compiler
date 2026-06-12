# Research: sources/rust/library/alloctests/benches/slice.rs

## Purpose
Benchmarks allocation-backed slice and `Vec` operations that are implemented through slice APIs: iteration, concatenation and joining, prefix/suffix checks, contains, zeroing, random insertion/removal, sorting, reversing, and rotating. It gives `alloc` maintainers performance signals for hot slice paths across ordered, random, string, byte, and large-element inputs.

## Important APIs/Data Structures
`test::Bencher` and `black_box` drive all `#[bench]` functions. Local generators such as `gen_ascending`, `gen_descending`, `gen_random`, `gen_random_bytes`, `gen_strings`, and `gen_big_random` build repeatable inputs. Macro families `sort!`, `sort_strings!`, `sort_expensive!`, `sort_lexicographic!`, `reverse!`, and `rotate!` expand into many benchmark cases. `F64x4` is a local large-ish value used to measure rotation of non-scalar payloads.

## Control Flow
Small direct benchmarks allocate or mutate a vector inside `b.iter`. Sorting benchmarks build a template vector outside the timing loop, clone it per iteration, sort with the selected slice method, and black-box the result. Reverse and rotate macros similarly clone or initialize representative buffers, execute the target slice primitive, and consume the output to keep optimization honest.

## Dependencies
Uses `std::ptr` for manual zeroing comparisons, `rand` distributions and `Rng` for generated data, and the unstable `test` crate. It depends on standard slice and vector methods including `sort`, `sort_unstable`, `sort_by`, `reverse`, `rotate_left`, `rotate_right`, `concat`, `join`, `starts_with`, and `ends_with`.

## Integration Points
Compiled as part of the `alloctests` bench suite, this file is a performance companion to slice correctness tests and to the `alloc` slice/vec implementations. It covers both stable sort behavior and unstable sort behavior without importing the full implementation modules.

## Risks
Random inputs can make benchmark noise hard to compare unless seeds and platforms are controlled. Unsafe/manual zeroing comparisons need to remain valid for the buffer length and type. Macro-generated benchmarks can hide duplicated assumptions, especially around clone cost versus operation cost.

## Test/Build Signals
The primary signal is `cargo bench`/libtest benchmark throughput and `b.bytes` where set. Build requires nightly-only `test` support and the `rand` test dependency. Regressions show up as slower sort, rotate, search, or fill timings rather than assertion failures.
