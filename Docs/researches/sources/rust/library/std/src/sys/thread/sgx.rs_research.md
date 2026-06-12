# Research: sources/rust/library/std/src/sys/thread/sgx.rs

## Purpose
`thread/sgx.rs` implements thread support for Fortanix SGX by queuing tasks for enclave execution and using usercalls for sleep/yield. It also exposes a small wait/notify helper used by SGX threading internals.

## Important APIs/Data Structures
- `Thread(task_queue::JoinHandle)` wraps an SGX task queue join handle.
- `DEFAULT_MIN_STACK_SIZE` is `4096`.
- `task_queue` module bridges `ThreadInit` jobs to SGX thread execution.
- `wait_notify` module defines notifier/waiter pairs.
- Methods `Thread::new` and `Thread::join`.
- Free functions `current_os_id`, `sleep`, and `yield_now`.

## Control Flow
Creating a thread enqueues a `ThreadInit` task into the SGX task queue and returns a join handle. The queued task initializes Rust thread state and runs the closure inside the enclave. Join waits for task completion. Sleep and yield call SGX usercalls or PAL thread APIs rather than ordinary OS threads directly.

## Dependencies
- `crate::sys::pal::abi::{thread, usercalls}`.
- `ThreadInit`, `Duration`, and SGX task queue helpers.

## Integration Points
- Selected by `thread/mod.rs` for Fortanix SGX.
- The module's `JoinNotifier` is re-exported for SGX-specific synchronization with spawned tasks.

## Risks
- Enclave thread scheduling depends on host-provided usercalls while preserving enclave data confidentiality.
- Join notification must not be lost when a task exits quickly.
- Stack size is minimal and must remain compatible with enclave runtime requirements.

## Test/Build Signals
- SGX tests should cover spawn/join, sleep/yield, and join notification.
- Enclave-specific tests should confirm no OS thread name leakage through this backend.
