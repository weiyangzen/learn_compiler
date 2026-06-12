# Research: sources/rust/src/tools/miri/src/shims/unix/linux_like/sync.rs

## Purpose
`sync.rs` implements Linux-like `SYS_futex` syscall behavior for Miri. It models the wait and wake operations needed by pthreads, Rust synchronization, and other futex-backed libraries.

## Important APIs and Data Structures
`LinuxFutex` wraps a `FutexRef` and implements `SyncObj`, letting Miri associate a futex wait queue with a guest memory address.

`futex(ecx, varargs, dest)` is the public syscall implementation. Its `varargs` include the syscall number, matching the raw `syscall(SYS_futex, ...)` calling convention.

Supported operations include `FUTEX_WAIT`, `FUTEX_WAIT_BITSET`, `FUTEX_WAKE`, and `FUTEX_WAKE_BITSET`, with `FUTEX_PRIVATE_FLAG` ignored and `FUTEX_CLOCK_REALTIME` handled for timeouts.

## Control Flow
The function reads the futex address, operation, and value from the syscall varargs, then treats the address as an `i32` place regardless of the guest wrapper type.

For wait operations, it parses optional timeout and bitset arguments. It rejects a zero bitset, reads `timespec` when present, selects monotonic or real-time clock, and chooses relative timeout for `FUTEX_WAIT` or absolute timeout for `FUTEX_WAIT_BITSET`. It then performs a sequentially consistent fence, atomically reads the futex value with acquire ordering, and blocks only if the value still equals the expected value. Ready wakeups write zero; timeouts set `ETIMEDOUT`; mismatched values return `EAGAIN`.

For wake operations, it finds or creates the address-associated futex object, parses the optional bitset, rejects a zero bitset, executes a sequentially consistent fence, wakes matching waiters, and writes the number of woken threads as the syscall result.

Unsupported futex operations abort with an unsupported-operation diagnostic.

## Dependencies
The implementation depends on Miri's sync-object table, `FutexRef`, atomic fence/read helpers, timeout handling, libc futex constants, vararg checking, errno helpers, and thread blocking/unblocking.

## Integration Points
Linux raw syscall dispatch calls this function for `SYS_futex`. Higher-level pthread and Rust synchronization code reaches it through libc or syscall paths. The same fence rationale informs the FreeBSD `_umtx_op` implementation in the listed FreeBSD sync file.

## Risks
Only a subset of futex operations is supported; requeue, PI, robust-list, and other advanced operations are absent. The correctness of deadlock avoidance depends on the SeqCst fence plus atomic acquire read pattern described in the comments. Real-time timeouts are incompatible with isolation and are checked accordingly. Address reuse intentionally creates independent futex queues when allocation identity changes.

## Test and Build Signals
Signals include Miri concurrency tests for futex wait/wake ordering, timed waits, bitset filtering, mismatched values, invalid bitsets, and pthread/Rust synchronization on Linux targets. Build signals include libc futex constants and syscall integration.
