# Research: sources/rust/compiler/rustc_thread_pool/src/broadcast/tests.rs

## Purpose
Tests the broadcast and spawn-broadcast behavior for global pools, custom pools, nested pool interactions, panic handling, and scheduling races.

## Important APIs/Data Structures
The tests exercise `crate::broadcast`, `crate::spawn_broadcast`, `ThreadPoolBuilder`, pool methods `broadcast`, `spawn_broadcast`, `spawn`, and `install`. Synchronization uses channels, `Arc`, `AtomicUsize`, sleeps, and panic channels.

## Control Flow
Tests collect worker indices from broadcasts and compare them with expected ranges. Async broadcast tests send results through channels. Panic tests run blocking broadcasts under `halt_unwinding` or use a custom `panic_handler`. Race tests repeatedly broadcast while workers sleep briefly.

## Dependencies
Depends on the broadcast module, thread-pool builder, unwind helper, standard channels, atomics, and thread timing utilities. Some tests are cfg-ignored for wasm/emscripten or non-unwind panic runtimes.

## Integration Points
These tests validate `broadcast/mod.rs`, registry broadcast queues, panic handler integration, and interactions with regular spawned jobs. They also exercise custom pool creation from `lib.rs` APIs.

## Risks
Ignored `broadcast_mutual` and `broadcast_mutual_sleepy` tests document unresolved nested blocking-pool risks. Timing-based sleep race coverage is probabilistic. Channel collection assumes all async jobs run before pool drop or after a following blocking broadcast.

## Test/Build Signals
Run via the crate unit test suite. Expected signals are exact index coverage, panic counts, and no hangs in sleep-race loops. Ignored tests should not be treated as active coverage.
