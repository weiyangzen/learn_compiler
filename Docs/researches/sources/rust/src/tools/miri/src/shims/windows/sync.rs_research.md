# Research: sources/rust/src/tools/miri/src/shims/windows/sync.rs

## Purpose

This file implements Windows synchronization shims for Miri. It covers `INIT_ONCE` one-time initialization and Windows address-wait primitives (`WaitOnAddress`, `WakeByAddressSingle`, and `WakeByAddressAll`) using Miri's concurrency and sync-object infrastructure.

## Important APIs/data structures

- `WindowsInitOnce` wraps `InitOnceRef` and implements `SyncObj`.
- `WindowsFutex` wraps `FutexRef` and implements `SyncObj`.
- `EvalContextExtPriv::init_once_get_data` lazily creates and retrieves per-address `INIT_ONCE` synchronization state using static initialization bytes.
- `EvalContextExtPriv::init_once_try_begin` performs the non-blocking state transition for `InitOnceBeginInitialize`.
- `EvalContextExt` implements public shim methods for `InitOnceBeginInitialize`, `InitOnceComplete`, `WaitOnAddress`, and wake operations.

## Control flow

`init_once_get_data` dereferences the Windows `INIT_ONCE` layout and uses the first byte as an initialization flag for Miri's immovable sync state. If the underlying pointer field is not zero on first use, the shim treats the object as improperly initialized or overwritten.

`InitOnceBeginInitialize` validates flags and context, obtains the `InitOnceRef`, writes the pending flag and BOOL result when initialization can begin or has already completed, and otherwise enqueues the active thread. The queued callback retries `init_once_try_begin` when woken.

`InitOnceComplete` accepts either success flags or `INIT_ONCE_INIT_FAILED`, rejects non-null context, requires the state to be `Begun`, and then calls either `init_once_complete` or `init_once_fail`.

`WaitOnAddress` validates that the size is a power of two no larger than eight bytes, computes an optional timeout deadline, performs a sequentially consistent fence, atomically reads the futex word, compares it with the supplied comparison value, and blocks through Miri's futex machinery if they match. Wake operations fence, obtain the address-associated futex object, and wake one or all waiters.

## Dependencies

The implementation depends on Miri concurrency modules: `init_once::{EvalContextExt, InitOnceStatus}`, `sync::{AccessKind, FutexRef, SyncObj}`, futex wait/wake helpers, callbacks, and unblock kinds. It uses `rustc_abi::{FieldIdx, Size}` for Windows layout projection and size-aware scalar reads.

## Integration points

These methods are dispatched from `windows/foreign_items.rs`. They integrate Windows APIs with Miri's data-race/synchronization tracking by registering `SyncObj` instances at interpreted memory addresses and by using Miri's scheduler blocking callbacks.

The `SyncObj` implementation forbids `INIT_ONCE` accesses while its queue is non-empty and deletes sync state on writes, which connects Windows one-time initialization to Miri's memory model checks.

## Risks

Only a subset of Windows synchronization behavior is modeled. `InitOnceBeginInitialize` supports only zero flags and null context. `InitOnceComplete` supports only success or init-failed flags and null context. Context values are not modeled.

`WaitOnAddress` supports sizes up to eight bytes and only power-of-two sizes. Timeout behavior depends on Miri's monotonic clock and futex deadline machinery. The code uses the Linux futex implementation's fence rationale, so memory-ordering mismatches would affect subtle concurrent tests.

## Test/build signals

There are no local tests in this file. Runtime validation checks include unsupported flag rejection, UB on invalid `INIT_ONCE` state, invalid-parameter last-error behavior for bad wait sizes, and assertions in wake callbacks. Build correctness depends on Windows `INIT_ONCE` layout matching the projection assumptions.
