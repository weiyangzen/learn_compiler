# Research: sources/rust/library/alloc/src/boxed/iter.rs

## Purpose

This file implements iterator-related behavior for boxed iterators, boxed slices, and boxed strings. It lets `Box<I>` forward iterator methods to the boxed iterator, gives `Box<[T]>` owned and borrowed iteration, and provides `FromIterator` collection paths into `Box<[T]>` and `Box<str>`.

## Important APIs/data structures

- `impl<I: Iterator + ?Sized, A: Allocator> Iterator for Box<I, A>` forwards `next`, `size_hint`, `nth`, and `last`.
- Private trait `BoxIter` specializes `last`: unsized iterator boxes fold manually, while sized iterator boxes call `I::last`.
- `DoubleEndedIterator`, `ExactSizeIterator`, and `FusedIterator` are forwarded for boxed iterators with matching bounds.
- `impl<S: ?Sized + AsyncIterator + Unpin> AsyncIterator for Box<S>` forwards `poll_next` through `Pin::new(&mut **self)`.
- Negative `!Iterator` impls for `Box<[I], A>`, `&Box<[I], A>`, and `&mut Box<[I], A>` prevent overlap with blanket `IntoIterator` behavior.
- `IntoIterator for Box<[I], A>` consumes the boxed slice via `into_vec().into_iter()`.
- Borrowed boxed slices iterate through `slice::Iter` and `slice::IterMut`.
- `FromIterator` impls build `Box<[I]>` through `Vec` and build `Box<str>` through `String` for chars, string refs, `String`, boxed str, and `Cow<str>`.

## Control flow

Boxed iterator methods dereference the `Box` and delegate to the underlying iterator. The `last` path uses specialization to avoid object-safety or unsized limitations: the default consumes via `fold(None, some)`, while the sized implementation moves out of the box and invokes the concrete iterator's `last`. Boxed slice consumption first turns the allocation into a `Vec`, then uses the vector iterator. String collection concatenates or encodes into a `String` and then converts to `Box<str>`.

## Dependencies

The file depends on `core::iter::FusedIterator`, `core::async_iter::AsyncIterator`, `core::pin::Pin`, `core::slice`, task polling types, `crate::alloc::Allocator`, `crate::boxed::Box`, `crate::vec`, and, with global OOM handling, `Cow`, `String`, and `Vec`.

## Integration points

These impls define how `Box<dyn Iterator>` behaves in ordinary iterator chains, how `for` loops consume or borrow boxed slices, and how `collect::<Box<[T]>>()` and `collect::<Box<str>>()` work. The negative impls are important for edition and trait-coherence behavior around boxed-slice `into_iter`, especially with blanket `IntoIterator for T where T: Iterator`.

## Risks

The specialization-based `BoxIter::last` must preserve behavior for unsized iterator trait objects and sized concrete iterators. The async iterator impl requires `Unpin`; changing that bound would affect pinning soundness. Removing negative impls risks coherence conflicts or method resolution regressions for boxed slices. Collection impls depend on `not(no_global_oom_handling)` because they allocate via `Vec` or `String`.

## Test/build signals

Doc and compile coverage should confirm `Box<dyn Iterator>` forwarding, `last` behavior for sized and unsized iterators, boxed slice iteration by value/reference/mutable reference, and `collect` into boxed slices and boxed strings. Edition-sensitive tests around explicit `.into_iter()` on boxed slices are relevant because the file comments document special dispatch handling.
