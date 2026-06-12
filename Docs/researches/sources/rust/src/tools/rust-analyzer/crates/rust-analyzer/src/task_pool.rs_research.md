# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/task_pool.rs

## Purpose

`task_pool.rs` wraps `stdx::thread::Pool` so rust-analyzer background jobs can send typed results back to the main loop through a shared `crossbeam_channel::Sender`. It also defines the channel pair used for deferred tasks that must run after change processing.

## Important APIs/Data Structures

- `TaskPool<T>` stores a `Sender<T>` and a `Pool`.
- `TaskPool::new_with_threads(sender, threads)` creates the wrapper with a fixed worker count.
- `TaskPool::spawn(intent, task)` runs a closure returning `T` and sends its result to the main loop channel.
- `TaskPool::spawn_with_sender(intent, task)` runs a closure that receives a cloned `Sender<T>`, allowing it to send multiple progress/results.
- `TaskPool::len` and `is_empty` expose queued/running pool state.
- `DeferredTaskQueue` stores a sender/receiver pair for `DeferredTask` messages.

## Control Flow

Callers create a pool with the main loop's task sender. For single-result work, `spawn` clones the sender, runs the closure on the thread pool, and sends the closure result. For progress-producing work, `spawn_with_sender` gives the closure a sender so it can emit begin/report/end messages or multiple tasks.

`ThreadIntent` is forwarded to `stdx::thread::Pool::spawn`, letting callers classify work as worker or latency-sensitive. The main loop receives the results as `Event::Task` through its selected channels.

`DeferredTaskQueue` is not a thread pool itself. It is a simple channel bundle for tasks that should be queued until after `GlobalState::process_changes` has run.

## Dependencies

The module depends on `crossbeam_channel::Sender`, `stdx::thread::{Pool, ThreadIntent}`, `std::panic::UnwindSafe`, and `crate::main_loop::DeferredTask`.

## Integration Points

`GlobalState` owns task pools and uses them from `main_loop.rs` and `reload.rs` to run diagnostics, cache priming, workspace fetches, build-script execution, proc-macro loading, deferred index checks, and many request handlers.

`TaskPool<T>` is generic, but in the main rust-analyzer loop `T` is usually `main_loop::Task`. The formatting pool uses the same idea to prioritize formatting responses.

## Risks

Both `spawn` and many call sites use `sender.send(...).unwrap()`. If the receiver is dropped because the main loop exited or panicked, worker threads will panic while sending.

Closures must be `UnwindSafe + Send + 'static`; captured state must be snapshot-safe. Capturing mutable `GlobalState` or non-static borrowed data would be invalid, so callers usually pass snapshots or cloned config.

`spawn_with_sender` gives workers freedom to send multiple messages. Callers must preserve begin/report/end ordering and eventually send completion messages expected by operation queues.

## Test/Build Signals

There are no in-file tests. Coverage comes from integration behavior: background request completion, diagnostics batches, progress reporting for workspace/build/proc-macro/cache priming, and clean shutdown without channel panics. Compiling the rust-analyzer crate validates the generic bounds and task message types.
