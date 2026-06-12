# Research: sources/rust/compiler/rustc_thread_pool/src/thread_pool/tests.rs

## Purpose
This module tests `ThreadPool` behavior around panic propagation, worker termination, sleeping-worker shutdown, failed construction, nested installation, scheduling order, in-place scoped work, and cooperative yielding.

## Important APIs/Data Structures
The tests use `ThreadPool`, `ThreadPoolBuilder`, `join`, `Scope`, `ScopeFifo`, channels, `Arc`, `Mutex`, and `AtomicUsize`.

Helper functions `join_a_lot`, `count_handler`, and `wait_for_counter` create load, count lifecycle callbacks, and wait for callback-owned counters to be released after worker shutdown.

## Control Flow
`panic_propagate` asserts that panic inside `install` is resumed to the caller. `workers_stop` and `sleeper_stop` clone the registry, drop the pool, and wait until workers stop, including after an idle sleep period.

`failed_thread_stack` configures an enormous stack to force thread creation failure and checks start/exit handler counts remain balanced. `panic_thread_name` catches a panic during thread naming and verifies already-started workers exit.

`self_install` ensures a one-thread pool can install into itself without deadlocking. `mutual_install` variants are ignored but document cross-pool deadlock expectations.

Order tests validate `ThreadPool::spawn` LIFO and `ThreadPool::spawn_fifo` FIFO behavior in active tests; scope order tests are currently ignored. In-place scope tests verify that work spawned from a non-worker context can still run in a one-thread pool while the caller waits. Yield tests queue a spawn and call `yield_now` or `yield_local` from `registry::in_worker`.

## Dependencies
The module depends on `std::sync` primitives, channels, and crate internals enough to access `thread_pool.registry` and `crate::registry::in_worker`.

## Integration Points
These tests span `thread_pool/mod.rs`, spawn scheduling, registry shutdown, sleep/wake behavior, unwind handling, builder thread creation, and scope implementation.

## Risks
Some concurrency tests rely on timeouts or sleeps, especially sleeper and counter-release checks. Ignored tests leave mutual pool install and scope ordering documented but unenforced. Stack failure behavior is platform-sensitive.

## Test/Build Signals
Active tests check unwinding support, non-wasm thread behavior, and correct LIFO/FIFO spawn ordering in a single-thread pool. Panic thread-name testing is ignored when panic unwinding is not available.
