# Research: sources/rust/library/std/tests/thread_local/tests.rs

## Purpose
This file is the main behavior suite for `thread_local!` keys. It tests per-thread state, destructor execution, destructor reentrancy, circular TLS initialization/destruction, join ordering after TLS destructors, and availability of `thread::current()` from TLS destructors on fast TLS targets.

## Important APIs/Data Structures
- `thread_local!`, `LocalKey::with`, and `LocalKey::try_with` are central.
- `Signal(Arc<(Mutex<bool>, Condvar)>)` coordinates destructor completion with the main thread.
- `NotifyOnDrop` sends a signal from its `Drop` implementation.
- `UnsafeCell<Option<T>>` is used to mutate TLS contents directly inside tests.
- `AtomicU8` models a rendezvous state machine in `join_orders_after_tls_destructors`.

## Control Flow
Early tests check isolated thread-local state and access failure during destruction. Destructor tests spawn threads that install `Drop` values into TLS and then wait for signals produced during thread teardown. Circular and self-referential tests create TLS values whose destructors access or reinitialize related TLS keys. The join-order test launches two threads and uses atomics/yields to detect whether a join returns before TLS destructors complete.

## Dependencies
The file uses `std::cell::{Cell, UnsafeCell}`, atomics, `Arc`, `Mutex`, `Condvar`, `thread`, `LocalKey`, and `thread_local!`. Target cfgs gate the `thread_current_in_dtor` test on `target_thread_local`.

## Integration Points
These tests validate the TLS runtime behavior that `std::thread` and the `thread_local!` macro expose. They also encode assumptions about destructor ordering relative to `JoinHandle::join`.

## Risks
The tests intentionally use unsafe mutation through `UnsafeCell` and one `static mut` counter to construct hard destructor scenarios. The join-order test can have false negatives by design, though failures are expected to indicate a real ordering bug. Slow TLS platforms cannot satisfy `thread_current_in_dtor`.

## Test/Build Signals
Passing tests signal that TLS initialization, destruction rounds, reentrant destructor behavior, and join/destructor ordering are functioning for the target.
