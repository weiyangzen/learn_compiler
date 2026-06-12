# Research: sources/rust/library/alloc/src/collections/btree/mem.rs

## Purpose

This file provides low-level replacement helpers for B-tree code that needs to move a value out of `&mut T`, compute a replacement, and write the new value back. Its key contract is intentionally severe: if the replacement closure panics after the original value has been read out, the process aborts instead of allowing unwinding through an uninitialized location.

## Important APIs/Data Structures

- `take_mut<T>(v: &mut T, change: impl FnOnce(T) -> T)` replaces a value with a transformed value and discards any auxiliary result. It is marked `#[allow(dead_code)]` as an illustration and future-use helper.
- `replace<T, R>(v: &mut T, change: impl FnOnce(T) -> (T, R)) -> R` moves the current value out, invokes `change`, writes the replacement, and returns the extra result.
- Internal `PanicGuard` implements `Drop` by calling `intrinsics::abort()`. It is forgotten only after `ptr::write` restores the location.

## Control Flow

`replace` creates a `PanicGuard`, then uses `ptr::read` to move `T` out of the referenced location without dropping it. It calls the supplied closure with that owned value. If the closure returns normally, the helper writes the new value back with `ptr::write`, forgets the guard, and returns the result. If the closure panics before the write completes, the guard's `Drop` aborts the process, preventing unwinding with an invalid `&mut T` target.

`take_mut` is a small wrapper around `replace`, converting a `T -> T` closure into a `T -> (T, ())` closure.

## Dependencies

- Uses `core::intrinsics::abort` for the panic guard.
- Uses `core::ptr::{read, write}` behavior through `ptr` for raw moves and writes.
- Uses `core::mem::forget` to disarm the abort guard after successful replacement.

## Integration Points

- The file is declared by `collections/btree/mod.rs` as `mod mem`.
- It is intended for internal B-tree mutation paths where a value must be temporarily moved out while preserving strong panic behavior.
- The listed files do not show a direct call from `map.rs` or `entry.rs`; this module remains available to sibling B-tree internals.

## Risks

- The helper is intentionally abort-on-panic. Using it around user callbacks changes panic behavior from unwinding to process abort, so call sites must reserve it for cases where unwinding would be unsound.
- `ptr::read` and `ptr::write` require strict discipline: double-drop, forgotten replacement, or aliasing bugs would be unsafe.
- Because `take_mut` is allowed dead code, future users may miss the stronger panic semantics unless they read the function-level documentation.

## Test/Build Signals

- No local tests are defined in this file.
- Build signal is primarily compile-time inclusion through `btree/mod.rs`.
- Behavioral validation would need to come from sibling module tests that exercise any call sites using `replace` or `take_mut`.
- No build was run as part of this research pass; conclusions are based on the listed source files only.
