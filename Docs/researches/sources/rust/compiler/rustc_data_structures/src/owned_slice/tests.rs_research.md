# Research: sources/rust/compiler/rustc_data_structures/src/owned_slice/tests.rs

## Purpose
The tests verify that `OwnedSlice` keeps its owner alive, supports repeated slicing, handles fallible construction, and satisfies dynamic thread-safety expectations.

## Important APIs/Data Structures
The file exercises `slice_owned`, `try_slice_owned`, `OwnedSlice::slice`, dereferencing to `[u8]`, and `crate::defer` to observe owner drop.

## Control Flow
Smoke tests create slices from vectors and static bytes. Chained tests wrap an `OwnedSlice` in another owned slice or call `.slice` repeatedly. The failure test returns `Err(())` from the slicer. The drop test stores an `OnDrop` owner and verifies the flag changes only after the `OwnedSlice` is dropped.

## Dependencies
The tests depend on `Arc`, atomics, `Deref`, `defer`, and sync trait assertion helpers.

## Integration Points
The send/sync test ties `OwnedSlice` to the crate's dynamic marker system. The boxed test guards against assumptions that would violate `Box` uniqueness rules.

## Risks
The tests do not directly detect raw-pointer aliasing issues; they validate observable behavior for representative owners.

## Test/Build Signals
Passing tests show that owner drop is delayed by `OwnedSlice`, chained slice views remain valid, and `try_slice_owned` preserves errors.
