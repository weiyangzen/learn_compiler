# Research: sources/rust/library/core/src/iter/adapters/map_windows.rs

## Purpose
Implements unstable `MapWindows<I, F, N>`, mapping overlapping fixed-size windows of iterator items by reference.

## Important APIs/data structures
- `MapWindows<I, F, const N>` stores the mapping closure and `MapWindowsInner`.
- `MapWindowsInner<I, N>` lazily initializes an optional `Buffer<I::Item, N>`.
- `Buffer<T, N>` semantically stores `2 * N` `MaybeUninit<T>` slots and a `start` index so windows can slide with fewer moves.
- `Buffer::try_from_iter`, `push`, `as_array_ref`, `Clone`, and `Drop` maintain initialization invariants.

## Control flow
- Construction rejects `N == 0` and checks ZST array size overflow.
- On first advancement, `next_window` collects the first `N` items; if unavailable, iteration ends.
- Later calls fetch one new item, push it into the buffer, drop the outgoing item, and expose the current `[T; N]` by shared reference to the closure.
- When the source returns `None`, the buffer is taken and dropped.
- Size hint subtracts `N - 1` until the initial window is buffered, then mirrors the source.

## Dependencies
- Uses `MaybeUninit`, `SizedTypeProperties`, `ptr`, `fmt`, and `FusedIterator`.
- Relies heavily on unsafe pointer casts, copies, and drops inside `Buffer`.

## Integration points
- Re-exported as unstable `MapWindows`.
- Created by `Iterator::map_windows`.
- Implements `FusedIterator` when the source is fused, `ExactSizeIterator` when the source is exact-size, plus `Debug` and `Clone`.

## Risks
- Buffer invariants are central: exactly `N` initialized elements must exist at `start..start + N`, and all other slots must be treated as uninitialized.
- `push` must remain panic-safe around source `next`, pointer copying, writing, start updates, and dropping outgoing elements.
- ZST and very large `N` cases need explicit overflow handling.
- Closure receives references into the internal buffer; the buffer must not be mutated until the closure returns.

## Test/build signals
- Tests should include `N == 0` panic, short sources, exact window counts, clone behavior, ZST items, dropping/panic scenarios, and fused/exact-size behavior.
- Build signal is the unstable `iter_map_windows` feature and unsafe code validation in core tests/Miri-style checks.
