# Research: sources/rust/src/tools/miri/src/shims/unix/macos/sync.rs

## Purpose

This file implements macOS-specific synchronization shims for Miri: `os_unfair_lock` and Apple's `os_sync_wait_on_address` / `os_sync_wake_by_address` APIs. It models enough behavior for std and user code while using Miri's internal mutex, futex, timeout, atomic, and scheduler machinery.

## Important APIs and Data Structures

- `MacOsUnfairLock` tracks either an active unfair lock backed by `MutexRef` or a lock copied while held (`PermanentlyLockedByUnknown`).
- `MacOsFutexTimeout` classifies futex waits as no timeout, relative timeout, or absolute deadline, carrying the operand references needed by foreign item dispatch.
- `MacOsFutex` stores a `FutexRef`, expected value size, and shared/non-shared flag state for a wait queue at a target address.
- Private `os_unfair_lock_get_data` lazily initializes and retrieves sync metadata for `os_unfair_lock_s`.
- Public methods implement `os_sync_wait_on_address`, `os_sync_wake_by_address`, `os_unfair_lock_lock`, `os_unfair_lock_trylock`, `os_unfair_lock_unlock`, and owner assertions.

## Control Flow

For `os_sync_wait_on_address`, the shim reads address, expected value, size, flags, and optional timeout operands; validates nullness, 4/8-byte size, alignment, supported flags, and supported clock; performs a sequentially consistent fence; atomically reads the target value; initializes or retrieves the address-associated `MacOsFutex`; checks consistency of size/shared flags across queued waiters; and either blocks on the futex or returns the current waiter count. Wake calls validate the address, size, and flags, retrieve the same queue, reject no-waiter or mismatched-parameter cases, fence, wake one or all waiters, and return zero.

For `os_unfair_lock`, the shim lazily treats a zero `os_unfair_lock_s` value as an active lock and a copied initialized value as permanently locked by an unknown owner. Blocking lock aborts on reentrant acquisition and queues behind another thread. Trylock returns false if locked. Unlock aborts if the active thread is not the owner and resets the memory word to zero once the lock becomes quiet. Owner assertion APIs abort or succeed according to the current owner and also reset quiet locks where appropriate.

## Dependencies

The file depends on Miri concurrency sync primitives (`MutexRef`, `FutexRef`, `SyncObj`), scheduler blocking/unblocking, atomic read/write/fence helpers, timeout clocks, libc constants for macOS flags and clocks, target layout information for `os_unfair_lock_s`, and little-endian target assumptions.

## Integration Points

`macos/foreign_items.rs` calls these methods for `os_sync_*`, `os_unfair_lock_*`, and dynamically resolved macOS 11 synchronization functions. The implementation shares Miri's general sync-object storage with pthread sync shims, participates in data-race/immovability tracking, and updates thread blocking state through futex and mutex queues.

## Risks

The model intentionally does not cover every Darwin edge case: copied held unfair locks become an unsupported/permanently-locked state, and exited-owner behavior is not exactly reproduced. Futex validation is strict about waiter size/shared flag consistency and only supports `OS_CLOCK_MACH_ABSOLUTE_TIME` as a monotonic-clock equivalent. The code assumes macOS target little-endianness for the unfair-lock memory marker. Incorrect reset-to-zero behavior could affect whether moved locks are accepted after becoming quiet.

## Test and Build Signals

Build signals are successful macOS-target compilation with the sync extension trait imported by foreign item dispatch. Runtime signals include std synchronization tests on macOS, direct tests for `os_unfair_lock` lock/trylock/unlock/assertion behavior, futex wait/wake with 4- and 8-byte values, timeout paths returning `ETIMEDOUT`, mismatched size/flag validation returning `EINVAL`, and no spurious data-race or move diagnostics for valid quiet-lock reuse.
