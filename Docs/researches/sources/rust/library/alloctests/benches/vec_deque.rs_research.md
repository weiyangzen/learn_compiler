# Research: sources/rust/library/alloctests/benches/vec_deque.rs

## Purpose
Benchmarks `VecDeque` construction, growth, iteration, consuming iteration, folding, chunked iteration, array conversion, and extension from different iterator shapes. It targets ring-buffer behavior and trusted-length optimizations.

## Important APIs/Data Structures
Uses `VecDeque`, `vec_deque` iterators, `mem`, `Bencher`, and `black_box`. Local helper `into_iter_helper` benchmarks forward and wrapped consuming iterators. Public APIs include `push_back`, `iter`, `iter_mut`, `try_fold`, `into_iter`, `next_chunk`, `from`, `extend`, and chained iterators.

## Control Flow
Benchmarks build deques in empty, contiguous, or wrapped states, then time iteration, folding, collection-like extension, or conversion. Some cases construct known ring-buffer layouts before timing so both logical order and physical wraparound paths are exercised.

## Dependencies
Depends on `std::collections::{VecDeque, vec_deque}`, `std::mem`, and the unstable libtest benchmark harness. The measured code is the standard `VecDeque` implementation.

## Integration Points
Runs with other `alloctests` benches and provides performance coverage for deque APIs whose semantic tests live in separate test modules. It is an integration point for iterator trait implementations such as `TrustedLen` and chunking.

## Risks
Ring-buffer layout matters; fixture changes that stop producing wrapped buffers can remove coverage. `mem` operations and consuming iterators must not accidentally include setup in timed sections. Nightly iterator APIs can change signatures.

## Test/Build Signals
Benchmark timings for new/grow/iterate/extend paths are the main signal. Build requires nightly `test` and iterator chunk support. Regressions appear as slower wrapped iteration, consuming iteration, or trusted-length extension.
