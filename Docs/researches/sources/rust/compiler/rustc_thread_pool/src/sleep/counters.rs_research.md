# Research: sources/rust/compiler/rustc_thread_pool/src/sleep/counters.rs

## Purpose
Packs sleep-state counters into one atomic word for the thread-pool sleep algorithm. It tracks sleeping threads, inactive threads, and the jobs event counter used to avoid lost wakeups.

## Important APIs/Data Structures
`AtomicCounters` wraps an `AtomicUsize`. `Counters` is a decoded snapshot. `JobsEventCounter` exposes `DUMMY`, `as_usize`, `is_sleepy`, and `is_active`. Constants define bit widths, shifts, `THREADS_MAX`, and increments for sleeping, inactive, and JEC fields.

## Control Flow
Threads call `add_inactive_thread` when entering idle search, `sub_inactive_thread` when finding work, `try_add_sleeping_thread` when actually going to sleep, and `sub_sleeping_thread` after wakeup. Producers call `increment_jobs_event_counter_if` to toggle JEC state based on whether the previous state was sleepy or active.

## Dependencies
Depends only on atomic operations and pointer-width cfg to choose thread-counter bit width. It is consumed by the broader `sleep` module.

## Integration Points
`crate::max_num_threads()` exposes the limit derived from `THREADS_MAX`. The sleep algorithm uses these counters to decide when to wake idle/sleeping workers after internal or injected jobs arrive.

## Risks
Bit packing must not let sleeping/inactive counters overflow or JEC updates corrupt thread counters. Seq-cst ordering is used deliberately to coordinate with latch wakeup races. `THREADS_MAX` differs on 32-bit and 64-bit targets, affecting supported pool sizes.

## Test/Build Signals
Signals are indirect: broadcast sleep-race tests, join repeated-counter tests, max thread count behavior, and absence of missed-wakeup deadlocks under scheduling stress. Debug assertions catch invalid counter transitions in test builds.
