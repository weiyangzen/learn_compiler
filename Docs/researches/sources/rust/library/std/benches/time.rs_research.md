# Research: sources/rust/library/std/benches/time.rs

## Purpose
This file benchmarks `Instant::now()` under different levels of thread contention.

## Important APIs/Data Structures
The `bench_instant_threaded!` macro generates five benchmarks with 0, 1, 3, 7, and 15 helper threads. It uses `Arc<AtomicBool>` as a stop flag and `test::{Bencher, black_box}`.

## Control Flow
Each generated benchmark starts helper threads that loop on `Instant::now()` while the atomic flag is true. The measured loop takes two instants and asserts monotonic ordering. After measurement, it clears the flag and joins all helper threads.

## Dependencies
The benchmarks depend on `std::thread`, `std::sync`, atomics, `std::time::Instant`, and the unstable `test` crate. They are disabled on `wasm32`.

## Integration Points
Included by `benches/lib.rs` as part of `stdbenches`. It specifically targets platform time implementations and synchronization effects.

## Risks
Results are highly platform, scheduler, and CPU-load dependent. The helper threads intentionally consume CPU, so bench noise and machine contention are expected.

## Test/Build Signals
Compilation verifies `Instant` and threading availability for supported targets. Runtime success also checks basic monotonicity under contention.
