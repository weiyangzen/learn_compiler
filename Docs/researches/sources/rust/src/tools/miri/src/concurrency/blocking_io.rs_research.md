# Research: sources/rust/src/tools/miri/src/concurrency/blocking_io.rs

## Purpose
This file manages host blocking I/O without blocking the whole interpreter. It registers host-backed file descriptions with `mio::Poll`, records readiness, and unblocks Miri threads whose requested I/O interest becomes ready.

## Important APIs/data structures
`SourceFileDescription` is the trait for file descriptions containing a `mio::event::Source` and readiness state. `BlockingIoInterest` represents read, write, or read/write interest. `BlockingIoSourceReadiness` records readable, writable, closed, and error flags and can be OR-merged from `mio` events. `BlockingIoManager` owns the optional `Poll`, event buffer, and a `BTreeMap<FdId, BlockingIoSource>` of registered sources plus blocked threads.

## Control flow
`BlockingIoManager::new` creates a poller only when host communication is enabled. `register` attaches a source to the poll registry for readable and writable interests and stores a weak file-description reference. `poll` calls `Poll::poll`, converts returned tokens to `FdId`, updates each source readiness, refreshes epoll active events, and unblocks threads whose readiness now fulfills their interest. `block_thread_for_io` records the current thread on the source and either invokes the callback immediately if already ready or blocks the thread with an optional deadline.

## Dependencies
The module depends on `mio`, Miri file-description abstractions (`FdId`, `FileDescriptionRef`, weak refs, and epoll extension methods), Miri thread blocking APIs, and `Deadline` from clock handling. It asserts that all runtime operations except construction happen with isolation disabled.

## Integration points
Socket, pipe, and other host I/O shims that expose `mio::Source` integrate by implementing `SourceFileDescription`, registering/deregistering with `BlockingIoManager`, and using `block_thread_for_io` when an operation would block. Epoll integration is updated whenever source readiness changes.

## Risks
Registered sources must deregister during destruction after removal from the file-description table; weak-reference upgrade assumptions enforce that lifetime discipline. The callback passed to `block_thread_for_io` must remove the blocked interest, or stale blocked-thread entries remain. Host readiness is nondeterministic and unavailable under isolation. Spurious OS wakeups mean callers must recheck readiness after wake.

## Test/build signals
Signals come from host I/O and epoll shim tests that block, time out, wake on readiness, and deregister sources. Platform-specific `mio` behavior and isolation-mode assertions should be covered by CI configurations that exercise both communication modes.
