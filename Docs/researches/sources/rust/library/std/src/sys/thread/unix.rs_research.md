# Research: sources/rust/library/std/src/sys/thread/unix.rs

## Purpose
`thread/unix.rs` implements Rust thread operations for Unix-family and WASI-like targets using pthreads plus per-platform helpers for CPU counts, thread IDs, naming, sleep, and cgroup-aware parallelism.

## Important APIs/Data Structures
- `Thread { id: libc::pthread_t }`.
- Target-specific `DEFAULT_MIN_STACK_SIZE` constants.
- `Thread::new`, `join`, `id`, and `into_id`; `Drop` detaches unjoined threads.
- Free functions `available_parallelism`, `current_os_id`, multiple cfg-specific `set_name` implementations, `sleep`, `sleep_until`, and `yield_now`.
- `cgroups` module computes CPU quota limits on Linux/Android.
- `min_stack_size()` handles platform pthread stack minimums.

## Control Flow
Thread creation initializes pthread attributes, adjusts stack size to at least the platform minimum and page alignment, transfers a boxed `ThreadInit` to `pthread_create`, and runs a trampoline that installs stack-overflow handling before executing the Rust closure. Join consumes the handle and calls `pthread_join`; drop detaches. Parallelism first checks affinity/quota where supported, then falls back to sysconf or platform sysctl APIs. Sleep loops around interrupted syscalls and some targets implement absolute `sleep_until`.

## Dependencies
- `libc` pthreads, scheduler, sysconf/sysctl, nanosleep/clock APIs, and platform-specific thread naming functions.
- `crate::sys::pal::conf`, `crate::sys::stack_overflow`, weak symbol helpers, and Linux cgroup filesystem parsing.
- `ThreadInit`, `CStr`, `Duration`, and `io`.

## Integration Points
- Selected by `thread/mod.rs` for Unix-family and WASI targets.
- Pthread mutex/condvar/parking backends are selected for many of the same targets.
- Public `available_parallelism()` reflects affinity and cgroup constraints through this file.

## Risks
- Stack-size rounding must handle libc-specific limits without causing invalid pthread attributes.
- Thread name APIs differ significantly by OS and may truncate or reject names.
- CPU quota parsing can become stale as cgroup formats or mount layouts vary.
- Sleep must handle EINTR and clock differences without returning too early.

## Test/Build Signals
- Unix CI should cover spawn/join/detach, stack-size edge cases, naming, sleep interruption, and parallelism under affinity/cgroup limits.
- Platform-specific builds should validate each cfg-specific `set_name`, `current_os_id`, and `sleep_until` path.
