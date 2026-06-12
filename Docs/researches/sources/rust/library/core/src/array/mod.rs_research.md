# Research: sources/rust/library/core/src/array/mod.rs

## Purpose

`array/mod.rs` is the core library's main implementation module for fixed-size arrays. It exports array construction helpers, slice/array conversions, trait implementations for the array primitive, array methods such as `map` and `each_ref`, and internal support for `Iterator::next_chunk`.

## Important APIs and Data Structures

- Public helpers include `repeat`, `from_fn`, unstable `try_from_fn`, `from_ref`, and `from_mut`.
- `TryFromSliceError` represents failed slice-to-array conversion and implements `Display`, `Error`, and `From<Infallible>`.
- Trait impls cover `AsRef`, `AsMut`, `Borrow`, `BorrowMut`, `TryFrom` from shared and mutable slices, `Hash`, `Debug`, reference `IntoIterator`, `Index`, `IndexMut`, `PartialOrd`, `Ord`, `Copy`, `Clone`, `TrivialClone`, and `Default` up to length 32 through a macro.
- `SpecArrayClone` specializes array cloning for `TrivialClone` by using `ptr::read`; the default clones through `from_fn`.
- Inherent array methods include `map`, unstable `try_map`, `as_slice`, `as_mut_slice`, `each_ref`, `each_mut`, and unstable split helpers.
- `Guard<'a, T>` tracks partially initialized `MaybeUninit` buffers and drops initialized elements on unwind.
- `SpecNextChunk` and helpers implement `iter_next_chunk`, with a `TrustedLen` specialization.

## Control Flow

Array generation through `from_fn` wraps the closure in `NeverShortCircuit` and delegates to `try_from_fn`. `try_from_fn` creates a `MaybeUninit` buffer and calls `try_from_fn_erased`, which fills the buffer sequentially under a `Guard`. On success the guard is forgotten and the buffer is assumed initialized; on failure or panic the guard drops only initialized elements.

`map` uses `try_map` with a never-short-circuit wrapper. `try_map` wraps the source array in `ManuallyDrop`, drains elements through `drain::Drain`, and calls `try_from_fn`, ensuring source elements are moved exactly once and partially produced output is cleaned up on failure. Slice-to-array conversions check length by using slice `as_array` or `as_mut_array`; copying conversions first obtain an array reference and then copy.

`iter_next_chunk` dispatches through `SpecNextChunk`. The generic version repeatedly calls `next` until the output buffer fills or the source iterator ends, returning a partial `IntoIter` on short input. The `TrustedLen` specialization uses `size_hint().0` to decide whether it can read exactly `N` or only the known remaining count through unchecked `next` calls.

## Dependencies

The module depends on sibling modules `ascii`, `drain`, `equality`, and `iter`, and publicly re-exports `iter::IntoIter`. It uses `MaybeUninit`, `ManuallyDrop`, pointer helpers, `Try`/`Residual`/`FromResidual`, `ControlFlow`, `Destruct`, `TrustedLen`, `repeat_n`, `Borrow`, `Hash`, formatting, and slice iterators. Several APIs depend on unstable const traits and const-evaluation support.

## Integration Points

This is the integration point for primitive array behavior in `core`. It feeds `Iterator::next_chunk` through `iter_next_chunk`, exposes `array::IntoIter`, shares equality with `array/equality.rs`, uses `drain` to implement fallible mapping, and delegates byte-array ASCII helpers through the private `ascii` module. Its trait impls define how arrays interact with slices, hashing, formatting, indexing, ordering, borrowing, and reference iteration throughout the standard library.

## Risks

The highest-risk code is partial initialization and movement. `Guard::initialized` must always match the number of initialized slots or panic cleanup can leak or double-drop elements. `try_map` must coordinate source draining and output initialization so failures do not drop moved values twice. The `TrustedLen` specialization trusts an unsafe trait contract; using it with an incorrect iterator could make unchecked `next` unsound. `each_ref` and `each_mut` rely on pointer-to-reference layout equivalence after filling pointer arrays, while split helpers rely on slice chunk methods to enforce `M <= N`.

## Test and Build Signals

Signals include doc tests and library tests for `from_fn`, `try_from_fn`, `repeat`, conversions from slices, reference iteration, array `map` and `try_map`, `each_ref`/`each_mut`, array splitting, and `Iterator::next_chunk` partial results. Drop-count and panic tests are important for `Guard`, `try_map`, and chunking. Build coverage should include const-generic lengths, zero-length arrays, `Copy` and non-`Copy` elements, `TrustedLen` iterators, const-evaluable array APIs, and codegen-sensitive chunk paths.
