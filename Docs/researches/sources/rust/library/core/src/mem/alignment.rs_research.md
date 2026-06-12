# Research: sources/rust/library/core/src/mem/alignment.rs

## Purpose

This file defines the unstable `mem::Alignment` type, a transparent wrapper representing a nonzero power-of-two `usize` usable as a Rust abstract-machine alignment value.

## Important APIs/Data Structures

- `pub struct Alignment` stores an `AlignmentEnum` field solely to encode the validity invariant.
- `Alignment::MIN` is alignment 1.
- `Alignment::of<T>()`, `of_val`, and unsafe `of_val_raw` produce typed or value-derived alignments.
- `Alignment::new` validates a `usize`; unsafe `new_unchecked` constructs after a caller-provided power-of-two guarantee and checks it with `assert_unsafe_precondition!`.
- Conversion/accessors include `as_usize`, deprecated `as_nonzero`, `as_nonzero_usize`, `log2`, `mask`, and crate-private const `max`.
- Trait impls provide `Debug`, `TryFrom<usize>`, `TryFrom<NonZero<usize>>`, `From<Alignment> for usize/NonZero<usize>`, ordering, hashing, and defaulting to `MIN`.
- `AlignmentEnum` has one discriminant per possible power of two for 16-, 32-, and 64-bit targets.

## Control Flow

Construction flows through `new`, which checks `usize::is_power_of_two`, or through `new_unchecked`, which enforces the same condition as an unsafe precondition before transmuting from `usize` to `Alignment`. Value-derived alignment calls delegate to `mem::align_of_val` or `align_of_val_raw` and then use `new_unchecked` because those intrinsics return valid alignments. Accessors transmute back to `NonZero<usize>` or `usize`-equivalent forms.

## Dependencies

The module depends on `MetaSized`, `NonZero`, `assert_unsafe_precondition`, and `crate::{cmp, fmt, hash, mem, num}`. It uses `mem::SizedTypeProperties` for `of<T>()`, layout intrinsics through `mem`, and target pointer-width cfgs to enumerate valid values.

## Integration Points

`mem/mod.rs` re-exports `Alignment` behind `ptr_alignment_type` and `SizedTypeProperties::ALIGNMENT` exposes a canonical `Alignment` for sized types. Pointer APIs can use `Alignment::mask()` and conversion impls. The `TryFromIntError(NotAPowerOfTwo)` path integrates with numeric conversion errors.

## Risks

The validity invariant is central: any path producing zero or non-power-of-two values is immediate undefined behavior if represented as `Alignment`. Transmute-based conversions depend on `AlignmentEnum` covering every possible valid power for the target width and on size/alignment asserts. `of_val_raw` inherits all raw-DST layout preconditions from `mem::align_of_val_raw`. Large representable alignments may not be supported by allocators or linkers.

## Test/Build Signals

Signals include compile-time layout assertions in the file, const-eval tests for constructors and conversions, target-width builds covering all `AlignmentEnum` definitions, UB-check/Miri tests for `new_unchecked`, and doctests for `MIN`, `of_val`, `log2`, and pointer masks. A full library build is needed because this type feeds `SizedTypeProperties`.
