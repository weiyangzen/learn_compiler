# Research: sources/rust/src/tools/miri/src/concurrency/data_race.rs

## Purpose
This file implements Miri's vector-clock data-race detector and the atomic-operation hooks that integrate it with weak-memory emulation and GenMC mode. It models C/C++-style happens-before, atomic fences, release sequences, mixed atomic sizes, allocation/deallocation races, and local-variable clocks before locals become addressable memory.

## Important APIs/data structures
Public ordering enums (`AtomicRwOrd`, `AtomicReadOrd`, `AtomicWriteOrd`, `AtomicFenceOrd`) mirror valid Rust atomic orderings by operation type. `ThreadClockSet` stores a thread's happens-before clock plus fence and sequentially-consistent metadata. `GlobalState` owns all thread/vector-index state, reuse candidates, and SC fence/write clocks. `VClockAlloc` stores per-allocation byte-range metadata in a `DedupRangeMap<MemoryCellClocks>`. `MemoryCellClocks` tracks last non-atomic write, non-atomic reads since that write, and optional `AtomicMemoryCellClocks`.

## Control flow
Non-atomic reads and writes enter through `VClockAlloc::read_non_atomic` and `write_non_atomic`, which iterate affected byte ranges and report races against stored clocks. Atomic operations enter via `EvalContextExt` methods such as `read_scalar_atomic`, `write_scalar_atomic`, RMW, exchange, compare-exchange, and fence. In vector-clock mode they validate access legality, suppress ordinary access hooks while performing the memory operation, update clocks, and optionally update weak-memory store buffers. In GenMC mode they delegate memory-model choices to `GenmcCtx`. Thread create, join, and terminate hooks maintain happens-before edges and enable vector-index reuse.

## Dependencies
The detector depends on `vector_clock::{VClock, VTimestamp, VectorIdx}`, weak-memory extension hooks, `DedupRangeMap`, interpreter memory APIs, thread management, diagnostics (`TerminationInfo::DataRace`, `RacingOp`), random weak compare-exchange failure, and Miri configuration flags. It also consults `GlobalDataRaceHandler` to switch between disabled, vector-clock, and GenMC implementations.

## Integration points
Allocation metadata uses `AllocDataRaceHandler::Vclocks` with a `VClockAlloc` per allocation. Atomic intrinsic shims call the `EvalContextExt` methods in this file. Thread lifecycle code calls `GlobalState::thread_created`, `thread_joined`, and `thread_terminated`. Other synchronization primitives use `release_clock` and `acquire_clock` to establish happens-before edges.

## Risks
Correctness relies on every user-visible memory access and synchronization operation going through these hooks. Temporarily disabling race detection with `allow_data_races_*` must be tightly scoped and non-nested. Mixed-size atomic handling is conservative and can report UB for unsynchronized overlaps. Weak-memory emulation is incomplete by design and may miss some races while aiming to avoid false positives. Vector-index reuse is subtle and depends on all active clocks being caught up.

## Test/build signals
Signals include Miri data-race tests, atomic ordering tests, weak-memory tests, thread create/join tests, and diagnostics tests for reported racing spans. The file has no local unit-test module, so regressions usually appear through interpreter-level concurrency suites and compile-time coverage of all atomic intrinsic paths.
