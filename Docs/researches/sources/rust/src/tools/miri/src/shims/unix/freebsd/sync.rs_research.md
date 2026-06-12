# Research: sources/rust/src/tools/miri/src/shims/unix/freebsd/sync.rs

## Purpose
`sync.rs` implements FreeBSD's `_umtx_op` syscall subset for Miri. It models the futex-style wait and wake operations used by FreeBSD synchronization primitives.

## Important APIs and Data Structures
`FreeBsdFutex` wraps a `FutexRef` and implements `SyncObj`, allowing Miri to associate a wait queue with a guest memory address.

`UmtxTime` stores parsed `_umtx_time` data: timeout duration, whether it is absolute, and the selected timeout clock.

`EvalContextExt::_umtx_op` handles the syscall interface. `read_umtx_time` parses the FreeBSD extended timeout struct.

## Control Flow
`_umtx_op` reads the futex object pointer, operation, expected or wake count value, and timeout-related arguments. It recognizes `UMTX_OP_WAIT`, `UMTX_OP_WAIT_UINT`, `UMTX_OP_WAIT_UINT_PRIVATE`, `UMTX_OP_WAKE`, and `UMTX_OP_WAKE_PRIVATE`.

For wait operations, the shim chooses the object layout (`isize` for `WAIT`, `u32` for `WAIT_UINT` variants), executes a sequentially consistent fence, performs an atomic acquire read, and only blocks when the guest value equals the expected value. It creates or finds the address-associated `FreeBsdFutex`, parses optional timeout data from either `timespec` or `_umtx_time`, and calls `futex_wait`. Ready wakeups write zero; timeouts set `ETIMEDOUT`.

For wake operations, it finds or creates the address-associated futex object, fences, wakes up to `val` waiters, and writes zero because FreeBSD `_umtx_op` does not return the count of woken threads for these operations.

## Dependencies
The implementation depends on Miri's concurrency sync primitives (`FutexRef`, `SyncObj`), atomic read/fence helpers, timeout parsing, libc layout lookup for `timespec` and `_umtx_time`, and errno helpers.

## Integration Points
`freebsd/foreign_items.rs` routes the `_umtx_op` symbol into this implementation. Miri's global sync-object table stores the `FreeBsdFutex` by guest address. Thread blocking and unblocking flows through the interpreter scheduler.

## Risks
Only wait and wake operations are implemented; other `_umtx_op` requests abort as unsupported. Timeout interpretation depends on structure size disambiguation and FreeBSD-specific assumptions about plain `timespec` using `CLOCK_REALTIME`. Real-time timeouts are rejected under isolation. A mismatch between FreeBSD libc layouts and Miri's layout assumptions would affect timeout parsing.

## Test and Build Signals
Signals include FreeBSD-target tests for pthread mutexes/condition variables or Rust std synchronization that lowers to `_umtx_op`, timeout behavior, mismatched futex values, and wake counts. Build failures would likely involve missing libc constants or struct fields for `_umtx_time`.
