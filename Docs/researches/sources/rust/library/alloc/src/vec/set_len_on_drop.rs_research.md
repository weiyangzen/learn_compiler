# Research: sources/rust/library/alloc/src/vec/set_len_on_drop.rs

## Purpose

`set_len_on_drop.rs` provides an internal RAII helper that tracks a vector length in a local variable and writes it back when dropped. It exists to make bulk initialization loops easier for the optimizer and safer during unwinding.

## Important APIs/Data Structures

- `SetLenOnDrop<'a>` stores `len: &'a mut usize` and `local_len: usize`.
- `new` snapshots the current length.
- `increment_len` advances the local length after elements are initialized.
- `current_len` exposes the local length.
- `Drop` writes `local_len` back to the referenced length slot.

## Control Flow

Callers create the guard with a mutable reference to a `Vec` length field, perform writes into spare capacity, increment the guard after initialized elements are committed, and rely on `Drop` to restore the visible vector length on normal exit or panic.

## Dependencies

This file has no external imports. It is a private helper for vector internals that need precise length updates.

## Integration Points

`mod.rs` includes this module under `not(no_global_oom_handling)`. It supports extension paths where initialized length must be maintained even if cloning, iteration, or user code panics.

## Risks

The helper does not validate capacity or initialization; callers must increment only after a slot contains a valid `T`. Incorrect increments can make `Vec` drop uninitialized memory. Forgetting the guard or aliasing the referenced length would defeat the safety pattern.

## Test/Build Signals

Signals come from vector extension and panic-safety tests, especially cases where a clone or iterator panics mid-extend and already-initialized elements are dropped exactly once. There is no standalone public API test for this private helper.
