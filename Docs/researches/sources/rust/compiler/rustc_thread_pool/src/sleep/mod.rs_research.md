# Research: sources/rust/compiler/rustc_thread_pool/src/sleep/mod.rs

## Purpose
This module controls when worker threads in `rustc_thread_pool` spin, announce idleness, sleep on a condition variable, and wake in response to newly published jobs or latch notifications. It is the scheduler's low-level sleep/wake coordinator and also participates in deadlock detection by tracking active and user-blocked workers.

## Important APIs/Data Structures
`Sleep` owns per-worker `WorkerSleepState` entries, an `AtomicCounters` state machine, and a `Mutex<SleepData>` with `worker_count`, `active_threads`, and `blocked_threads`.

`IdleState` is a token proving a worker is idle. It records the worker index, idle rounds, and the `JobsEventCounter` observed when the worker becomes sleepy.

`WorkerSleepState` combines a `Mutex<bool>` and `Condvar`; the bool marks whether the worker is currently blocked by this module.

Important methods are `new`, `mark_blocked`, `mark_unblocked`, `start_looking`, `work_found`, `no_work_found`, `new_injected_jobs`, `new_internal_jobs`, `notify_worker_latch_is_set`, `wake_any_threads`, and `wake_specific_thread`.

## Control Flow
Workers call `start_looking` when they become idle, incrementing inactive-thread counters. Repeated `no_work_found` calls first yield, then mark the worker sleepy with `announce_sleepy`, then call `sleep` after the configured spin rounds.

`sleep` first checks the latch. If the latch is already set or cannot fall asleep, the worker returns to active search. Otherwise it verifies no job event counter change occurred, registers as sleeping, performs a final injected-job check, decrements active-thread state, releases the registry thread slot, and waits on the worker condvar until another thread clears `is_blocked`.

New jobs call `new_injected_jobs` or `new_internal_jobs`. Injected work adds a sequentially consistent fence before the common `new_jobs` path. `new_jobs` increments the jobs event counter when sleepy workers exist, compares idle and sleeping counts against the lower bound of available jobs, and wakes enough sleeping workers.

`wake_specific_thread` clears a worker's blocked flag, increments active-thread count, notifies its condvar, and decrements the sleeping counter.

## Dependencies
The module depends on `std::sync::{Mutex, Condvar}`, atomics, `thread::yield_now`, and `crossbeam_utils::CachePadded`. Within the crate it depends on `sleep::counters::{AtomicCounters, JobsEventCounter, THREADS_MAX}`, `latch::CoreLatch`, `registry::WorkerThread`, and the crate `DeadlockHandler` type.

## Integration Points
Registry workers use this module while polling local, stolen, and injected work. Latches coordinate with `sleep` so a worker blocked on a join/scope can be awakened when its awaited work completes. `WorkerThread::has_injected_job`, `registry.release_thread`, and `registry.acquire_thread` connect sleep state to the registry's active worker accounting.

The public thread-pool behavior seen in spawn, install, scope, and yield APIs relies on these counters to avoid losing work while also avoiding busy-spinning forever.

## Risks
The code is highly race-sensitive. Incorrect memory ordering or missed jobs-event counter updates can let a worker sleep while runnable work exists. Miscounting sleeping or active workers can over-wake, under-wake, or trigger false deadlock handlers. The final injected-job check handles a rare counter rollover race; removing it could deadlock externally injected work. `deadlock_check` unwraps the handler when `active_threads == 0 && blocked_threads > 0`, so callers must only enable this path when a handler is present.

## Test/Build Signals
Relevant signals in the listed files include `thread_pool/tests.rs::sleeper_stop`, which drops a pool after giving workers time to sleep, and spawn/thread-pool tests that require sleeping workers to wake for asynchronous work. Build coverage requires the `sleep::counters` module and registry/latch APIs to agree with this module's counter protocol.
