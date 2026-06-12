# Research: sources/rust/library/std/tests/sync/rwlock.rs

## Purpose
This is a broad test suite for poisoned and nonpoisoned `RwLock` behavior. It covers basic read/write exclusion, concurrency stress, unsized values, value accessors, guard covariance, guard mapping/filtering, write-to-read downgrade, poisoning rules, closure-based nonpoison APIs, and platform-specific maximum reader behavior.

## Important APIs/Data Structures
- Standard APIs under test include `RwLock`, `RwLockReadGuard`, `RwLockWriteGuard`, `MappedRwLockReadGuard`, `MappedRwLockWriteGuard`, `TryLockError`, `into_inner`, `get_cloned`, `get_mut`, `set`, `replace`, `map`, `filter_map`, and `downgrade`.
- The imported `nonpoison_and_poison_unwrap_test!` macro runs many bodies against both poisoned and nonpoisoned lock variants using `maybe_unwrap` and `locks` bindings supplied by the macro.
- `NonCopy` and `NonCopyNeedsDrop` distinguish move-only values from values with destructors.
- `new_poisoned_rwlock` uses `panic::catch_unwind` and a write guard to construct an already-poisoned `RwLock<T>`.

## Control Flow
The first block uses macro-generated tests to run identical scenarios across lock variants. Stress tests spawn many readers and writers, then validate final state and no intermediate invalid values. Downgrade tests acquire write locks, mutate state, atomically downgrade to read guards, and assert competing writers cannot interleave. Poison tests deliberately panic under write or read guards and verify only write-side panics poison the lock. Mapping tests panic inside mapping closures and then check whether the lock was released and whether poison state is correct.

## Dependencies
The file uses standard concurrency primitives, `panic` utilities, atomics, `channel`, `thread`, `mem`, and `hint`. It also depends on `rand::Rng` and `crate::common::test_rng()` for randomized stress. The `cfg_select!` macro is used to tune maximum-reader expectations by platform.

## Integration Points
This file is an integration point for both `std::sync::poison` and `std::sync::nonpoison` APIs. It also encodes expected behavior for platform-specific rwlock backends such as futex, queue, SolidASP3, and no-thread implementations.

## Risks
Concurrency timing can expose platform flakiness; several macOS+Miri cases are cfg-disabled due to known provenance issues. The maximum-reader test intentionally leaks read guards with `mem::forget`, so it is sensitive to platform limits and should stay isolated. Guard mapping must be exception-safe or locks may remain held after panic.

## Test/Build Signals
The file contains many `#[test]` cases and macro-generated tests. `#[cfg_attr(not(panic = "unwind"), ignore)]` marks tests needing unwinding. Passing this suite is a strong signal that lock poisoning, mapping, downgrade atomicity, and reader-count bounds remain compatible with std expectations.
