# Research: sources/rust/library/core/src/array/iter.rs

## Purpose

`array/iter.rs` defines the public by-value iterator for arrays, `array::IntoIter<T, N>`. It turns `[T; N]` into an owned iterator that yields elements by value while preserving drop safety for not-yet-yielded elements and supporting forward, backward, exact-size, fused, trusted-length, and optimized random-access iteration.

## Important APIs and Data Structures

- `pub struct IntoIter<T, const N: usize>` stores `ManuallyDrop<InnerSized<T, N>>`, where `InnerSized` is `PolymorphicIter<[MaybeUninit<T>; N]>`.
- `InnerUnsized<T>` is the unsized `PolymorphicIter<[MaybeUninit<T>]>` view used for shared iterator logic.
- `impl IntoIterator for [T; N]` transmutes the owned array into `[MaybeUninit<T>; N]` and marks the full `0..N` range as alive.
- Constructors include deprecated `IntoIter::new`, unsafe `IntoIter::new_unchecked`, and `IntoIter::empty`.
- Inspection APIs `as_slice` and `as_mut_slice` expose the unyielded initialized elements.
- Iterator impls provide `next`, `fold`, `try_fold`, `advance_by`, `next_back`, `rfold`, `try_rfold`, and `advance_back_by`.
- Marker impls include `Default`, `ExactSizeIterator`, `FusedIterator`, unsafe `TrustedLen`, and unsafe `TrustedRandomAccessNoCoerce` for `T: NonDrop`.

## Control Flow

The `IntoIterator for [T; N]` path consumes the array, reinterprets it as `MaybeUninit` storage, creates an inner iterator with the full alive range, and wraps it in `ManuallyDrop`. Regular iteration forwards all element movement to the unsized `PolymorphicIter` methods after unsizing the inner field.

`Drop for IntoIter` checks `needs_drop::<T>()` before manually dropping the inner iterator. This preserves the historically public drop behavior while letting optimization remove unnecessary partial-drop work for non-dropping types. `__iterator_get_unchecked` reads an element from `as_mut_slice` without advancing state and is only enabled through `TrustedRandomAccessNoCoerce` for `T: NonDrop`, approximated here as `T: Copy`.

## Dependencies

The file depends on `iter_inner::PolymorphicIter` for the actual alive-range and drop logic, `MaybeUninit` for uninitialized storage, `ManuallyDrop` to control destruction, `IndexRange` for initialized ranges, `transmute_unchecked` to move from `[T; N]` into `[MaybeUninit<T>; N]`, and iterator traits from `crate::iter`. It also uses `NonZero` for `advance_by` residuals, `Try` for fallible folds, `fmt` for debugging, and `ptr::read` for unchecked random access.

## Integration Points

`array/mod.rs` publicly re-exports `IntoIter` and uses `IntoIter::new_unchecked` for partial results from array chunk construction. The iterator integrates with the `IntoIterator for [T; N]` language-facing array behavior, including pre-2021 edition method-dispatch compatibility. Iterator consumers rely on its exact length, double-ended behavior, and `as_slice`/`as_mut_slice` views.

## Risks

The main risk is double-drop or leak behavior around partially consumed arrays. Any method that reads an element must first or concurrently update the alive range in the inner iterator, except the trusted random-access path, which is restricted to non-dropping copy-like types. The unsafe transmute in `into_iter` depends on `MaybeUninit<T>` having the same size and alignment as `T`. `new_unchecked` pushes safety obligations to callers: the range must be canonical, in bounds, and actually initialized. Incorrect `TrustedLen` or random-access guarantees would create downstream unsafe-code hazards.

## Test and Build Signals

Signals include tests for consuming arrays of `Drop` types from the front and back, dropping partially consumed iterators, cloning iterators of `Clone` elements, using `new_unchecked` with partial buffers, empty iterators for non-zero `N`, and `as_slice`/`as_mut_slice` after mixed iteration. Build and optimization tests should cover `Copy` types, zero-sized types, const-generic lengths, and edition-specific `.into_iter()` behavior.
