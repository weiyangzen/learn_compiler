# Research: sources/rust/compiler/rustc_data_structures/src/aligned.rs

## Purpose

`aligned.rs` supplies a trait-based way to ask for the ABI alignment of sized and selected unsized pointee types in const contexts.

## Important APIs/Data Structures

- `align_of<T: ?Sized + Aligned>() -> Alignment` returns `T::ALIGN`.
- Unsafe trait `Aligned: PointeeSized` requires implementors to provide the true ABI alignment.
- Blanket impl for sized `T` uses `Alignment::of::<Self>()`.
- Slice impl for `[T]` uses the element alignment.

## Control Flow

Callers use `align_of::<T>()`; the associated constant comes either from the blanket sized implementation or the slice-specific unsized implementation. The safety contract states that custom impls must match the real ABI alignment.

## Dependencies

The file depends on `std::mem::Alignment` and `std::marker::PointeeSized`.

## Integration Points

It integrates with rustc data structures that need static alignment information for DSTs such as slices or compiler lists, where `std::mem::align_of` is not directly available.

## Risks

The trait is unsafe because a wrong `ALIGN` can break allocation, pointer casting, or layout assumptions. The blanket impl covers most types, so future explicit impls must avoid overlapping or inconsistent behavior.

## Test/Build Signals

Build signals include compiler support for `PointeeSized` and `Alignment`. Runtime/unit coverage would compare `align_of::<T>()` with `std::mem::align_of::<T>()` for sized types and slice element alignment for DSTs.
