# Research: sources/rust/library/coretests/benches/ascii/is_ascii.rs

## Purpose

Benchmarks alternative implementations of `[u8]::is_ascii` over aligned and deliberately unaligned slices.

## Important APIs and Data Structures

The key APIs are the local `benches!` macro, benchmark cases `case00_libcore` through `case04_while_loop`, helpers `is_ascii_align_to`, `is_ascii_align_to_unrolled`, and `contains_nonascii`. The file consumes `SHORT`, `MEDIUM`, and `LONG` byte corpora from its parent module.

## Control Flow

The macro expands each candidate over short, medium, long, and six unaligned medium/long slice ranges. Each run stores a mutable vector, black-boxes it, slices to the requested range, and evaluates the candidate. The aligned helpers split head/body/tail with `align_to`, scan word bodies for high bits, and fall back to byte iteration for edges.

## Dependencies

Depends on `test::{Bencher, black_box}`, parent ASCII corpora, `size_of`, `slice::align_to`, and integer construction through `usize::from_ne_bytes`.

## Integration Points

This is a child module of `benches/ascii.rs`; it isolates ASCII detection experiments from uppercase conversion experiments while sharing input strings.

## Risks

Unsafe alignment is sound for reading `u8` storage as words, but performance and behavior are architecture-sensitive. The unrolled helper depends on `[usize; 2]` alignment and all implementations assume valid byte slices, not UTF-8 strings.

## Test and Build Signals

Benchmark build requires the unstable `test` crate and the parent module constants. Useful signals are per-range benchmark names showing whether unaligned heads/tails change throughput or regress vectorization.
