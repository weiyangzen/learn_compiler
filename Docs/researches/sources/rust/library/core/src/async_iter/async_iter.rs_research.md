# Research: sources/rust/library/core/src/async_iter/async_iter.rs

## Purpose

`async_iter/async_iter.rs` defines the unstable core traits and compiler hooks for asynchronous iteration. It provides `AsyncIterator`, `IntoAsyncIterator`, blanket forwarding impls for mutable references and pinned pointer wrappers, and hidden lang items used by async generator desugaring.

## Important APIs and Data Structures

- `#[lang = "async_iterator"] pub trait AsyncIterator` has associated type `Item`, required `poll_next`, and default `size_hint`.
- `poll_next(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Option<Self::Item>>` is the core polling API.
- `impl<S: AsyncIterator + Unpin> AsyncIterator for &mut S` forwards polling through `Pin::new`.
- `impl<P> AsyncIterator for Pin<P> where P: DerefMut, P::Target: AsyncIterator` forwards through `as_deref_mut`.
- Hidden `Poll<Option<T>>` helpers `async_gen_ready`, `PENDING`, and `FINISHED` are lang items for async generator internals.
- `IntoAsyncIterator` mirrors `IntoIterator`, with `Item`, `IntoAsyncIter`, and `into_async_iter`.
- Blanket `IntoAsyncIterator for I where I: AsyncIterator` returns `self`.

## Control Flow

Implementers provide `poll_next`, which returns `Pending`, `Ready(Some(item))`, or `Ready(None)`. The default `size_hint` returns no bounds. For `&mut S`, polling pins the referenced `S` when `S: Unpin`; for `Pin<P>`, polling projects through the pinned deref target without moving it. `IntoAsyncIterator` conversion is identity for any async iterator.

## Dependencies

The file depends on `Pin`, `Context`, `Poll`, and `DerefMut`. It also depends on compiler-recognized lang item names for async iterator traits, `poll_next`, `into_async_iter`, and async generator ready/pending/finished states.

## Integration Points

This is the trait foundation re-exported by `async_iter/mod.rs`. Compiler async generator desugaring relies on the hidden `Poll<Option<T>>` helpers. Libraries implementing stream-like types use `AsyncIterator`, and generic consumers can accept `IntoAsyncIterator` once the unstable feature is enabled.

## Risks

Pinning semantics are the main safety-sensitive area. Forwarding impls must not move pinned targets, and the `&mut S` impl is only valid for `Unpin` types. The trait contract states that polling after `Ready(None)` is unspecified but still must not cause undefined behavior, so implementers cannot rely on callers for memory safety. Lang item names and signatures are compiler-coupled; small changes can break desugaring.

## Test and Build Signals

Signals include feature-gated builds for `async_iterator` and `async_gen_internals`, tests for manual async iterators, forwarding through `&mut` and `Pin<P>`, size-hint forwarding, `IntoAsyncIterator` identity conversion, and compiler tests for async generator desugaring that uses ready, pending, and finished helpers.
