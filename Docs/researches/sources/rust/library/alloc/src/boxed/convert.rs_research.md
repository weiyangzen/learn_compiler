# Research: sources/rust/library/alloc/src/boxed/convert.rs

## Purpose

This file centralizes conversion implementations for `Box`, including value-to-box allocation, pinning, boxed slice/string conversions, boxed array fallible casts, `Any` downcasting, and boxed `Error` construction/downcasting. It is the conversion bridge between `Box<T>`, `Pin<Box<T>>`, slice/string owned containers, trait-object boxes, and allocator-aware raw box representations.

## Important APIs/data structures

- `impl<T> From<T> for Box<T>` allocates with `Box::new` when global OOM handling is available.
- `impl<T: ?Sized, A: Allocator> From<Box<T, A>> for Pin<Box<T, A>>` delegates to `Box::into_pin` and preserves allocation in place.
- `From<&[T]>`, `From<&mut [T]>`, and `From<Cow<'_, [T]>> for Box<[T]>` clone borrowed data or reuse owned `Vec` storage.
- `From<&str>`, `From<&mut str>`, and `From<Cow<'_, str>> for Box<str>` clone borrowed text or reuse owned `String` storage.
- `From<Box<str, A>> for Box<[u8], A>` reinterprets the same allocation using `Box::into_raw_with_allocator` and `Box::from_raw_in`.
- `TryFrom<Box<[T]>> for Box<[T; N]>` and `TryFrom<Vec<T>> for Box<[T; N]>` enforce length equality before using the private `boxed_slice_as_array_unchecked`.
- `Box<dyn Any>`, `Box<dyn Any + Send>`, and `Box<dyn Any + Send + Sync>` expose safe `downcast` and unsafe `downcast_unchecked`.
- `From<E> for Box<dyn Error...>` boxes concrete errors, while `String`, `&str`, and `Cow<str>` become a local `StringError` wrapper.
- `dyn Error` downcast impls consume boxed trait objects and recover `Box<T>` when the runtime type matches.

## Control flow

Most conversion impls are thin delegation: borrowed data routes through `Box::clone_from_ref`, owned `Cow` routes through `Box::from` on the owned container, and pinned conversion calls `Box::into_pin`. Slice-to-array conversion first checks `len() == N`; only then does it erase the slice length metadata and reconstruct `Box<[T; N]>`. `Any` downcasts check `is::<T>()` before calling the unchecked raw-pointer cast; the unchecked method splits pointer and allocator, casts the object pointer to `*mut T`, and rebuilds the box. Error downcasts first coerce to `Box<dyn Error>` for shared logic, then restore auto-trait markers on the error path with `mem::transmute`.

## Dependencies

The file depends on `core::any::Any`, `core::error::Error`, `core::mem`, `core::pin::Pin`, `crate::alloc::Allocator`, `crate::boxed::Box`, and, behind `not(no_global_oom_handling)`, `Cow`, `String`, `Vec`, and formatting traits. It relies on allocator-aware `Box` raw APIs and on the layout compatibility of `str` bytes and slice/array representations.

## Integration points

These impls feed Rust's standard conversion traits, so they are used implicitly by `.into()`, `From::from`, `try_into`, error propagation patterns that box errors, and runtime type recovery from boxed `Any`/`Error`. The `Box<str> -> Box<[u8]>` and boxed-slice-to-array conversions integrate with allocator-preserving ownership transfer. The error conversions shape common APIs returning `Box<dyn Error>` and `Box<dyn Error + Send + Sync>`.

## Risks

The unsafe casts must preserve allocator provenance, allocation layout, and dynamic type correctness. `boxed_slice_as_array_unchecked` is only sound after an exact-length check. `downcast_unchecked` is UB if callers lie about the stored type. Error marker restoration with `mem::transmute` assumes the original boxed value already satisfied the corresponding auto-trait bounds before being temporarily coerced. Feature gating around `no_global_oom_handling` changes which conversions exist.

## Test/build signals

The file includes many doc examples and stability attributes that act as public API surface checks in the Rust tree. Fallible conversions have explicit `Err` paths preserving original ownership. Meaningful validation should cover compile tests for trait impl coherence, doctests for examples, array length mismatch behavior, allocator-preserving raw conversions, and Miri/UB-oriented tests for downcast and raw box reconstruction paths.
