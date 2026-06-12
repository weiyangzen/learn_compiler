# Research: sources/rust/library/std/src/sync/mpmc/context.rs

## Purpose

`context.rs` provides the thread-local blocking context used by MPMC channel operations to park, unpark, and atomically record which operation selected a blocked thread.

## Important APIs and Data Structures

- `Context` is a cloneable wrapper around `Arc<Inner>`.
- `Inner` stores selected operation state, an optional packet pointer, the owning `Thread`, and a channel-specific thread id.
- APIs include `Context::with`, `try_select`, `store_packet`, unsafe `wait_until`, `unpark`, and `thread_id`.

## Control Flow

`Context::with` retrieves or creates a cached thread-local context, resets its selection and packet fields, runs the caller, and stores the context back. Wakers race to select a waiting operation through `try_select`. `wait_until` loops loading the selection; if still waiting, it parks indefinitely or until a deadline, selecting `Aborted` on timeout.

## Dependencies

The file depends on `select::Selected`, `waker::current_thread_id`, `Cell`, `Arc`, atomic pointer/usize wrappers, `thread::Thread`, parking APIs, and `Instant`.

## Integration Points

Array, list, and zero channel flavors use `Context::with` around blocking send/receive operations. `SyncWaker` instances hold contexts and call `try_select`, `store_packet`, and `unpark` to complete blocked operations.

## Risks

`wait_until` is unsafe because only the context's owning thread may park on its stored `Thread` handle. Reusing cached contexts requires a complete reset to avoid stale operation or packet state. Selection ordering must prevent lost wakeups between registration, readiness recheck, and parking.

## Test and Build Signals

Signals include blocking send/recv timeout tests, channel disconnection wakeups, no hangs under concurrent wake races, and the dedicated `waker_current_thread_id` test that checks thread id stability across unnamed/current thread handles.
