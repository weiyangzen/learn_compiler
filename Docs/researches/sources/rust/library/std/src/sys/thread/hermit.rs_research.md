# Research: sources/rust/library/std/src/sys/thread/hermit.rs

## Purpose
`thread/hermit.rs` implements Rust thread operations for Hermit. It wraps Hermit ABI thread creation/joining, sleeping, yielding, and CPU-count queries.

## Important APIs/Data Structures
- `pub type Tid = hermit_abi::Tid`.
- `Thread { id: Tid }`.
- `DEFAULT_MIN_STACK_SIZE` is `1 << 20`.
- `Thread::new_with_coreid`, `Thread::new`, and `Thread::join`.
- Free functions `available_parallelism`, `sleep`, and `yield_now`.

## Control Flow
Thread creation boxes `ThreadInit`, passes a start trampoline to Hermit, and returns a `Thread` containing the Hermit task ID. Joining waits for the task to finish. Sleep and yield delegate to Hermit ABI calls, while available parallelism asks the runtime for processor count.

## Dependencies
- `hermit_abi` thread, sleep, yield, and processor APIs.
- `crate::thread::ThreadInit`.
- `crate::{io, ptr}` and `Duration`.

## Integration Points
- Selected by `thread/mod.rs` for `target_os = "hermit"`.
- Public thread builder and join handle code use this backend.

## Risks
- The boxed `ThreadInit` ownership must be transferred exactly once to the new thread.
- Stack size and optional core ID must match Hermit ABI expectations.
- Join must be called only for valid task IDs.

## Test/Build Signals
- Hermit builds should exercise spawn/join, sleeping, yielding, and available parallelism.
- Failure tests should validate error conversion from Hermit ABI status.
