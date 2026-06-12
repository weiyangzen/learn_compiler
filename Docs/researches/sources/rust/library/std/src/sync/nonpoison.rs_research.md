# Research: sources/rust/library/std/src/sync/nonpoison.rs

## Purpose

`nonpoison.rs` defines the public module boundary for experimental non-poisoning synchronization primitives. These locks behave like their poisoning counterparts but do not report panic-induced poisoned state.

## Important APIs and Data Structures

- `TryLockResult<Guard> = Result<Guard, WouldBlock>` is the nonblocking lock result type.
- `WouldBlock` represents failure to acquire a lock immediately.
- Re-exports include `Condvar`, `Mutex`, `MutexGuard`, `MappedMutexGuard`, `RwLock`, `RwLockReadGuard`, `RwLockWriteGuard`, `MappedRwLockReadGuard`, and `MappedRwLockWriteGuard`.
- Private submodules: `condvar`, `mutex`, and `rwlock`.

## Control Flow

This file has no runtime synchronization flow beyond formatting `WouldBlock`. It wires the module namespace by importing child modules and re-exporting their unstable public types under feature gates.

## Dependencies

It depends on `crate::fmt` for `Debug` and `Display` on `WouldBlock`. The re-exported types depend on the child module implementations and their feature gates such as `sync_nonpoison`, `nonpoison_mutex`, `nonpoison_condvar`, `nonpoison_rwlock`, and `mapped_lock_guards`.

## Integration Points

The module provides the `std::sync::nonpoison` namespace used by experimental callers and by its child condition-variable implementation, which imports `MutexGuard` and `mutex::guard_lock`.

## Risks

The primary compatibility risk is API shape: nonpoison result types intentionally omit `PoisonError`, so code cannot recover poisoned guards through this namespace. Feature-gate consistency matters because the module re-exports unstable primitives with separate tracking issues.

## Test and Build Signals

Signals include feature-gated builds for each nonpoison primitive, docs compiling with the matching feature attributes, and formatting tests or assertions for `WouldBlock` text.
