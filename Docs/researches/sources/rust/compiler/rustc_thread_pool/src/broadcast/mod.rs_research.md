# Research: sources/rust/compiler/rustc_thread_pool/src/broadcast/mod.rs

## Purpose
Implements blocking and asynchronous broadcast APIs that run a closure once on every worker thread in the current or specified registry.

## Important APIs/Data Structures
Public APIs are `broadcast`, `spawn_broadcast`, and `BroadcastContext`. Internal APIs are `broadcast_in` and `spawn_broadcast_in`. `BroadcastContext` exposes `index()` and `num_threads()`, and intentionally blocks auto `Send`/`Sync` via `PhantomData`. Broadcast jobs use `StackJob`, `ArcJob`, `CountLatch`, and `LatchRef`.

## Control Flow
`broadcast()` resolves the current registry and calls `broadcast_in`. `broadcast_in` builds one stack job per worker, injects them into per-worker broadcast queues, waits on a count latch while optionally executing the initiating thread's own job, then collects results and propagates panics. `spawn_broadcast_in` creates a shared `ArcJob`, increments registry termination counts for each worker, injects per-thread jobs, and decrements termination in each job after execution.

## Dependencies
Depends on `crate::registry::{Registry, WorkerThread}`, `crate::job::{ArcJob, StackJob}`, and latch types. It also uses atomic state to detect whether the initiating worker's broadcast job has started.

## Integration Points
Re-exported from `lib.rs` and used by `ThreadPool` methods and scoped broadcast spawning. Broadcast queues are managed by `Registry::inject_broadcast` and consumed by `WorkerThread::take_local_job`.

## Risks
The blocking API uses stack jobs, so lifetime and exactly-once execution are critical. Asynchronous broadcast must hold registry termination counts until every job runs. Panics must propagate for blocking broadcasts but go to the registry panic handler for async broadcasts. Per-thread broadcast ordering interacts with normal local work and spawn ordering.

## Test/Build Signals
`broadcast/tests.rs` checks global and custom-pool broadcast, async broadcast, mutual pool cases, panic propagation/handling, sleep races, and ordering after spawned work. Some mutual blocking tests are ignored and represent known unresolved risk.
