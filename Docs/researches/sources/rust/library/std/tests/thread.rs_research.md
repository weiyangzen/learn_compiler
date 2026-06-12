# Research: sources/rust/library/std/tests/thread.rs

## Purpose
This file tests standard thread APIs related to sleeping, thread-local macro parsing/hygiene, and `available_parallelism` availability. It includes regression coverage for long sleeps and the unstable `thread_sleep_until` feature.

## Important APIs/Data Structures
- `thread::sleep`, `thread::sleep_until`, `thread::spawn`, and `thread::available_parallelism` are under test.
- `Arc<Mutex<bool>>` observes whether a very long sleeping thread accidentally wakes.
- `thread_local!` declarations using `const { ... }` initializers validate parsing and name hygiene around internal macro implementation types.

## Control Flow
`sleep_very_long` spawns a thread sleeping for `Duration::new(u64::MAX, 0)`, waits briefly, and checks it did not finish. `sleep_until` calculates a deadline and verifies elapsed time meets the requested period. Two thread-local tests define local type aliases that could shadow macro internals and then compile/use thread-local keys. `available_parallelism` asserts the API returns `Ok` on supported targets.

## Dependencies
The file depends on `std::cell::{Cell, RefCell}`, `std::sync::{Arc, Mutex}`, `std::thread`, and `std::time::{Duration, Instant}`. It enables `#![feature(thread_sleep_until)]`.

## Integration Points
The tests integrate with target-specific test filtering through `cfg_attr` for no-thread targets, Miri, SGX timing, and platforms where `available_parallelism` is expected to panic.

## Risks
Sleep-based tests can be affected by scheduler stalls, but they assert only lower bounds or non-completion after a short wait. The long-sleep test intentionally leaks a sleeping thread and is ignored under Miri.

## Test/Build Signals
Compilation exercises `thread_local!` macro hygiene. Runtime passing indicates sleep/deadline semantics and parallelism querying behave as expected on the active target.
