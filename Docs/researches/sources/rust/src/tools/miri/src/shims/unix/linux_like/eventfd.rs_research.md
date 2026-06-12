# Research: sources/rust/src/tools/miri/src/shims/unix/linux_like/eventfd.rs

## Purpose
`eventfd.rs` implements Linux-like `eventfd` file descriptions for Miri. It models the kernel-maintained 64-bit counter, blocking reads/writes, nonblocking behavior, synchronization, and epoll readiness.

## Important APIs and Data Structures
`MAX_COUNTER` is `u64::MAX - 1`, matching the eventfd maximum counter value.

`EventFd` stores the counter, nonblocking mode, a vector clock, blocked reader thread ids, and blocked writer thread ids.

`FileDescription for EventFd` implements metadata, destruction, read, write, and Unix conversion. `UnixFileDescription for EventFd` implements `epoll_active_events`.

`EvalContextExt::eventfd` creates new eventfd descriptors and parses `EFD_CLOEXEC`, `EFD_NONBLOCK`, and unsupported `EFD_SEMAPHORE`.

Private helpers `eventfd_write` and `eventfd_read` implement counter updates, blocking, unblocking, vector-clock synchronization, and epoll notifications.

## Control Flow
`eventfd` reads the initial counter and flags, ignores close-on-exec, records nonblocking mode, rejects semaphore mode and unknown flags, and inserts an `EventFd` into the fd table.

Reads require a buffer of at least 8 bytes. If the counter is nonzero, the shim writes the old counter to guest memory, resets the counter to zero, acquires the eventfd clock, unblocks blocked writers, updates epoll readiness, and returns 8. If the counter is zero, it returns `WouldBlock` in nonblocking mode or blocks the current thread and retries on wake.

Writes require exactly 8 bytes and reject `u64::MAX`. If adding the supplied value stays within `MAX_COUNTER`, the shim updates the counter, releases into the eventfd clock, unblocks blocked readers, forces an epoll readiness update, and returns 8. If the addition would overflow the allowed counter range, it returns `WouldBlock` for nonblocking descriptors or blocks and retries on wake.

## Dependencies
The implementation depends on Miri's file-description framework, vector clocks, thread blocking/unblocking, guest memory reads/writes, errno conversion from `std::io::ErrorKind`, and epoll readiness update hooks.

## Integration Points
`linux/foreign_items.rs` exposes `eventfd`. `fd.rs` generic read/write helpers call `EventFd::read` and `EventFd::write`. `epoll.rs` queries `EventFd::epoll_active_events` and receives forced updates when counter state changes.

## Risks
`EFD_SEMAPHORE` is unsupported, so software requiring semaphore-like one-at-a-time reads will not run. The code intentionally unblocks all waiters in a fixed order and notes possible future randomization. Correct epoll behavior depends on forced edge updates, including spurious wakeups that some async runtimes rely on. Length checks intentionally match observed Linux behavior for writes requiring exactly 8 bytes.

## Test and Build Signals
Signals include eventfd read/write tests for blocking and nonblocking modes, invalid buffer lengths, counter overflow, `u64::MAX` writes, epoll integration, and vector-clock synchronization under concurrency. Build signals include compatibility with file-description reference APIs and epoll trait imports.
