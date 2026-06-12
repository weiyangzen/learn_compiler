# Research: sources/rust/compiler/rustc_thread_pool/src/spawn/tests.rs

## Purpose
This test module verifies asynchronous spawn behavior for global/static jobs, including execution from worker and non-worker contexts, panic forwarding, pool lifetime during outstanding jobs, and intended LIFO/FIFO scheduling order.

## Important APIs/Data Structures
The tests use `spawn`, `spawn_fifo`, `scope`, and `ThreadPoolBuilder`. Channels provide completion signals, and `Mutex` wraps senders used by panic handlers that may run concurrently.

Macros `test_order`, `spawn_send`, and `test_mixed_order` encode expected scheduling sequences for one-thread pools.

## Control Flow
`spawn_then_join_in_worker` spawns from inside `scope` and waits on a channel. `spawn_then_join_outside_worker` spawns from outside a worker and waits similarly.

`panic_fwd`, `custom_panic_handler_and_spawn`, and `custom_panic_handler_and_nested_spawn` configure panic handlers and assert that panics from spawned closures arrive as expected, including nested jobs using the same pool handler.

`termination_while_things_are_executing` drops the owning `ThreadPool` while a spawned job is blocked, then confirms the registry stays alive long enough for that job to spawn another job and complete.

The order tests build single-thread pools and compare collected channel values against LIFO, FIFO, or mixed expectations. Most direct `spawn`/`spawn_fifo` order tests in this file are ignored.

## Dependencies
The tests depend on `std::sync::mpsc::channel`, `std::sync::Mutex`, `std::any::Any`, and crate APIs from `spawn`, `scope`, and `ThreadPoolBuilder`.

## Integration Points
These tests exercise the `spawn/mod.rs` enqueue paths, registry panic handling, termination counts, current-registry selection for nested spawns, and worker-local FIFO queues.

## Risks
The ignored ordering tests document expected behavior but do not currently protect it in default test runs. Channel waits can hang if spawn wakeup or termination accounting regresses. Panic-handler tests are disabled when panic unwinding is unavailable, leaving abort-mode behavior less directly covered here.

## Test/Build Signals
Several tests are ignored on `emscripten` and `wasm` target families. Panic-forwarding tests require `panic = "unwind"`. Passing active tests signal that spawned jobs run, propagate panic payloads to handlers, and keep pools alive until asynchronous work drains.
