# Research: sources/rust/library/std/tests/sync/once.rs

## Purpose
This file tests `std::sync::Once` one-time initialization, concurrent stampede behavior, poisoning, forced recovery, and wait APIs.

## Important APIs/Data Structures
It uses `Once`, `AtomicBool`, `Ordering::Relaxed`, `mpsc::channel`, `Duration`, `panic`, and threads. Static `Once` values coordinate one-time closures.

## Control Flow
`smoke_once` calls `call_once` twice and verifies the closure runs once. `stampede_once` launches multiple threads that call the same `Once`, ensuring a single initialization and all waiters finish. Poison tests catch panics from `call_once`, verify later calls observe poison, and use `call_once_force` to recover. Wait tests check `wait`, `wait_force`, and behavior when initialization is in progress or poisoned.

## Dependencies
The file depends on thread support, channels for synchronization, duration sleeps for ordering, and panic unwinding for poison cases.

## Integration Points
It integrates `Once` with the scheduler, panic poisoning machinery, and the newer wait APIs that allow observers to block until initialization completes.

## Risks
Concurrency tests can hide races if synchronization is weak; channels and atomics provide observation. Poison behavior is unavailable under aborting panic strategy. Static mutable state in the stampede test is protected by `Once` semantics.

## Test/Build Signals
Passing assertions confirm single execution, wakeup of all waiters, poison propagation, force recovery, and wait completion. cfg attributes skip unwind-only tests where necessary.
