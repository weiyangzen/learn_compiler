# Research: sources/rust/src/tools/miri/src/concurrency/genmc/thread_id_map.rs

## Purpose
This file provides a bidirectional mapping between Miri `ThreadId` values and GenMC integer thread IDs. It isolates GenMC from assumptions about Miri's thread ID allocation while giving Miri a fast path back from GenMC scheduling decisions.

## Important APIs and Data Structures
- `ThreadIdMap` stores `miri_to_genmc: FxHashMap<ThreadId, i32>` and `genmc_to_miri: Vec<ThreadId>`.
- `Default` initializes the main thread mapping to `GENMC_MAIN_THREAD_ID`.
- `reset` clears all mappings and restores the main thread.
- `add_thread` assigns the next GenMC ID from the current reverse-map length.
- `get_genmc_tid` and `get_miri_tid` perform panicking lookups for already-registered threads.

## Control Flow
Initialization and reset both seed the maps with `ThreadId::MAIN_THREAD`. When a new Miri thread is created, `add_thread` converts the current reverse-vector length to an `i32`, records the forward mapping, pushes the Miri ID into the reverse vector, and returns the GenMC ID. Lookup from GenMC ID converts to `usize` and indexes the reverse vector; lookup from Miri ID reads the hash map.

## Dependencies
The mapping depends on `genmc_sys::GENMC_MAIN_THREAD_ID`, `rustc_data_structures::fx::FxHashMap`, and Miri's `ThreadId`. It is conceptually used by GenMC context scheduling, thread creation, joins, and active-thread lookup.

## Integration Points
GenMC code can use the map to translate Miri-created threads before sending them to the GenMC handle and to translate GenMC-selected threads back into `ThreadManager` IDs. The `reset` method supports GenMC's repeated execution exploration, where the main-thread mapping must be restored between runs.

## Risks
`add_thread` assumes GenMC thread IDs can be assigned as dense increasing integers matching vector indices. The file has a FIXME to verify that assumption remains valid. If Miri ever reuses `ThreadId`s while older reverse-map entries remain visible, the forward map is overwritten but the reverse map keeps historical entries. All lookup failures panic, which is appropriate for internal invariants but risky if GenMC returns an unexpected ID.

## Test and Build Signals
Useful tests should cover main-thread initialization, reset behavior, multiple thread additions, reverse lookup after additions, and behavior around Miri thread ID reuse assumptions if such reuse becomes possible. GenMC integration tests that create, schedule, join, and reset executions provide the strongest signal.
