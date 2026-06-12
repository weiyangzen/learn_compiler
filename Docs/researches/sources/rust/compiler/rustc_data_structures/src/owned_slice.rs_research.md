# Research: sources/rust/compiler/rustc_data_structures/src/owned_slice.rs

## Purpose
`OwnedSlice` provides an owned byte slice tied to an arbitrary owner, replacing owning-reference-style patterns with a smaller API that keeps the owner alive while exposing a selected `[u8]` view.

## Important APIs/Data Structures
`OwnedSlice` stores a raw `*const [u8]` plus an `Arc<dyn Send + Sync>` owner. Constructors are `slice_owned` and fallible `try_slice_owned`. `OwnedSlice::slice` derives a further slice from an existing owned slice. It implements `Deref<Target = [u8]>`, `Borrow<[u8]>`, and unsafe `Send`/`Sync`.

## Control Flow
Construction wraps the owner in an `Arc`, calls the slicer against the owner reference, and stores the resulting slice pointer. Deref reconstructs the slice from the raw pointer. Further slicing consumes `self`, computes a new pointer from the current bytes, and preserves the owner.

## Dependencies
The module uses `Arc`, `Borrow`, `Deref`, and the never type in `slice_owned`'s infallible conversion.

## Integration Points
`marker.rs` marks `OwnedSlice` as dynamically send/sync. It is useful for compiler caches that need byte views into owned buffers without copying.

## Risks
Safety depends on never mutating or moving the owner in ways that invalidate the stored slice pointer. The owner field is intentionally unused except for lifetime/drop ownership. The HRTB-like slicer contract is essential to prevent returning unrelated short-lived slices.

## Test/Build Signals
Tests cover vector, static, nested, fallible, boxed, drop-order, and dynamic send/sync behavior.
