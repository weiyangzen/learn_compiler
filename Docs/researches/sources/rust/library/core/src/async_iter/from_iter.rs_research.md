# Research: sources/rust/library/core/src/async_iter/from_iter.rs

## Purpose

`async_iter/from_iter.rs` provides an unstable adapter that turns a regular synchronous iterator into an `AsyncIterator`. It is a simple bridge: each poll immediately calls the underlying iterator's `next` and returns `Poll::Ready`.

## Important APIs and Data Structures

- `pub struct FromIter<I> { iter: I }` stores the wrapped iterator.
- `impl<I> Unpin for FromIter<I>` marks the adapter movable after pinning.
- `pub fn from_iter<I: IntoIterator>(iter: I) -> FromIter<I::IntoIter>` consumes any `IntoIterator`.
- `impl<I: Iterator> AsyncIterator for FromIter<I>` yields `I::Item`.
- `poll_next` returns `Poll::Ready(self.iter.next())`.
- `size_hint` delegates to `self.iter.size_hint()`.

## Control Flow

Creation converts the input into its concrete iterator and stores it. Polling ignores the task context because there is no asynchronous waiting; it immediately asks the inner iterator for the next value. If the inner iterator returns `Some`, the async iterator yields `Ready(Some(_))`; if it returns `None`, it yields `Ready(None)`.

## Dependencies

The file depends on the sibling `AsyncIterator` trait, `Pin`, `Context`, and `Poll`. It relies on `FromIter<I>` being `Unpin` so `Pin<&mut Self>` can be accessed mutably for the inner `next` call.

## Integration Points

`async_iter/mod.rs` publicly re-exports both `FromIter` and `from_iter`. This adapter gives the async-iterator module a basic constructor and a compatibility path for synchronous iterables in tests, examples, and generic code.

## Risks

The adapter never registers a waker and never returns `Pending`, which is correct only because the source iterator is synchronous. It inherits all post-exhaustion behavior from the wrapped iterator; repeated polling after `None` is not guaranteed to stay `None` unless the underlying iterator does. The manual `Unpin` impl must remain valid because the struct only pins a normal iterator field and does not create self-referential state.

## Test and Build Signals

Signals include tests converting arrays, ranges, and custom iterators, checking immediate `Ready` results, size-hint delegation before and after polling, clone/debug derived behavior when the inner iterator supports it, and feature-gated builds for `async_iter_from_iter`.
