# Research: sources/rust/library/alloctests/benches/vec_deque_append.rs

## Purpose
Implements a standalone custom benchmark for `VecDeque::append` on large deques. It records median nanoseconds over repeated append operations instead of using the libtest `#[bench]` harness.

## Important APIs/Data Structures
Uses `VecDeque<i32>`, `Instant`, constants `VECDEQUE_LEN`, `WARMUP_N`, and `BENCH_N`, plus `VecDeque::append`, `clone`, `Duration` sorting, and `println!` reporting.

## Control Flow
`main` builds two source deques, runs warmup appends on clones, then measures `BENCH_N` clone-and-append operations while timing only the append call. It sorts durations and prints the even-count median as `custom-bench vec_deque_append`.

## Dependencies
Depends only on `std::collections::VecDeque` and `std::time::Instant`. Unlike sibling bench files, it does not use `test::Bencher`.

## Integration Points
This file is meant to be built and run as a custom benchmark target in `alloctests`. It provides a focused append signal that may be awkward to capture through libtest because clone setup must be excluded from timing.

## Risks
The benchmark excludes clone time but still allocates during setup around the timed region, so allocator and cache state can affect measurements. Median calculation assumes `BENCH_N` is even. Wall-clock timing can be noisy across platforms.

## Test/Build Signals
The signal is the printed median nanoseconds per append. Build only requires the standard library. Runtime failures would be assertion failure on `BENCH_N` parity or resource exhaustion for the large deque length.
