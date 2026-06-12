# Research: sources/rust/library/std/src/sys/sync/thread_parking/xous.rs

## Purpose
`thread_parking/xous.rs` implements thread parking on Xous using ticktimer server condition objects. It maintains Rust's one-notification token state while delegating blocking to Xous services.

## Important APIs/Data Structures
- `Parker { state: AtomicI8, connection: Atomic<usize> }`.
- States: `NOTIFIED`, `EMPTY`, and `PARKED`.
- Methods: `new_in_place`, unsafe `park`, unsafe `park_timeout`, `unpark`, and `Drop`.
- Uses `TicktimerScalar` messages through `blocking_scalar` and `scalar`.

## Control Flow
The first blocking or unblocking operation lazily obtains a ticktimer connection. `park` consumes a notification or marks the parker parked and blocks through ticktimer. `park_timeout` uses a duration-bound ticktimer operation and reconciles state after timeout. `unpark` stores `NOTIFIED` and signals the ticktimer condition if a thread was parked. Drop frees the server-side resource.

## Dependencies
- Xous FFI scalar messaging.
- `ticktimer_server()` and `TicktimerScalar`.
- Atomics and `Pin<&Self>`.

## Integration Points
- Selected by `thread_parking/mod.rs` for `target_os = "xous"`.
- Used by public thread parking and synchronization algorithms that park threads.

## Risks
- Lazy server resource allocation and drop must not leak ticktimer objects.
- Timeout and unpark races require careful state reconciliation.
- Failure of ticktimer service calls can break liveness.

## Test/Build Signals
- Xous runtime tests should cover token semantics, timeouts, and repeated parker drops.
- Service-level tests should verify ticktimer resource cleanup.
