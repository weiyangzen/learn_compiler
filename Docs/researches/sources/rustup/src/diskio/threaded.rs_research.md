# Research: sources/rustup/src/diskio/threaded.rs

## Purpose

This file implements the threaded disk IO executor used to hide filesystem latency during rustup extraction. It dispatches writes and directory creation to a thread pool while managing reusable buffer pools under a memory budget.

## Important APIs and Data Structures

`Threaded` implements `Executor`. `Bucket` defines fixed buffer sizes from 4 KiB to 16 MiB. `PoolReference` wraps sharded-slab owned/mutable buffer references. `Pool` tracks slab pool, high watermark, in-use bytes, and bucket size. Internal `Task` carries completed work or a sentinel. `JoinIterator` drains completed work, and `SubmitIterator` accepts new work while throttling queued tasks.

## Control Flow

`Threaded::new` creates the thread pool, completion channel, and one primed buffer per bucket, then asserts high-water memory fits the budget. `get_buffer` chooses a bucket, creates an owned slab entry, reserves bucket capacity, and marks memory in use. `dispatch` returns a `SubmitIterator`; if the queue is below threshold it submits immediately, otherwise it drains completions first. Worker threads call shared `perform`, send chunk completions during incremental writes, then send final item completion. `join` waits until active file count reaches zero, joins the pool, sends a sentinel, and drains completions.

## Dependencies

It depends on `threadpool`, `sharded_slab`, `enum_map`, atomics, MPSC channels, `tracing`, and shared diskio types/functions.

## Integration Points

Selected by `diskio::get_executor` when effective IO threads exceed one. Dist unpacking relies on its backpressure and memory reuse to extract large archives efficiently.

## Risks

The queue threshold is heuristic. Memory accounting excludes allocator/slab/thread overhead and depends on completions reclaiming buffers. `Drop` calls `join` and ignores results, so late errors can be discarded during unwinding. Assertions guard wraparound and capacity invariants but can panic.

## Test/Build Signals

`diskio/test.rs` exercises threaded complete-file and incremental-file writes with `RUSTUP_IO_THREADS=2`, verifies content, and checks `buffer_used()` returns zero after completion.
