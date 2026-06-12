# Research: sources/rust/src/tools/rust-analyzer/crates/stdx/src/thread/pool.rs

## Purpose
This file implements a small thread pool that schedules jobs with explicit `ThreadIntent`. It lets rust-analyzer run latency-sensitive and background work on reusable workers.

## Important APIs and Data Structures
`Pool` owns a job sender, worker handles, and an `extant_tasks` counter. `Job` stores requested intent and boxed task. `Scope` supports scoped tasks through a `WaitGroup` and lifetime transmute.

## Control Flow
`Pool::new` starts fixed worker threads with 8 MiB stacks and initial `Worker` intent. Workers receive jobs, switch intent if needed, catch panics, run tasks, and decrement task count. `spawn` submits `'static` tasks. `scoped` creates a wait group, lets the caller submit scoped tasks, and waits before returning.

## Dependencies
It depends on `crossbeam_channel`, `crossbeam_utils::sync::WaitGroup`, standard atomics and panic handling, and local `thread::{Builder, JoinHandle, ThreadIntent}`.

## Integration Points
The pool is the shared execution primitive for rust-analyzer work that benefits from thread reuse and QoS switching.

## Risks
Scoped tasks use `unsafe transmute` from scoped lifetime to `'static`; correctness depends on `WaitGroup` ensuring all tasks finish before `scoped` returns. Panics are swallowed after catch-unwind, so callers must rely on panic hooks/logging. If sending fails, `unwrap` panics.

## Test/Build Signals
Build validates lifetime and threading API usage. Useful runtime tests would cover task completion count, scoped borrow safety, panic handling, and intent switching assertions in debug builds.
