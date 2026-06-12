# Research: sources/rust/library/core/src/iter/adapters/take.rs

## Purpose
Implements `Take<I>`, the adapter behind `Iterator::take`, yielding at most the first `n` source elements.

## Important APIs/data structures
- `Take<I> { iter, n }` stores the source and remaining yield budget.
- `SpecTake` specializes `fold` and `for_each`, with a trusted random-access fast path.
- Special impls make `Take<Repeat<T>>` and `Take<RepeatWith<F>>` exact-size, and `Take<Repeat<T>>` double-ended.
- Implements standard, double-ended, exact-size, fused, trusted fused, trusted length, source extraction, and in-place markers.

## Control flow
- `next` decrements `n` before returning the next source item.
- `nth` either consumes within the remaining budget or drains the budget and returns `None`.
- `try_fold` decrements budget for each yielded item and stops when it reaches zero.
- Double-ended methods trim items beyond the take window before yielding from the back.
- `advance_by` and `advance_back_by` update the remaining budget based on actual advancement.
- Trusted random-access fold/for_each iterate indexes `0..min(n, source.size())`.

## Dependencies
- Uses `cmp`, `ControlFlow`, `Try`, `NonZero`, `TrustedLen`, `TrustedRandomAccess`, and in-place traits.

## Integration points
- Re-exported as `Take`.
- Created by `Iterator::take`; commonly bounds infinite iterators such as `repeat`.
- Optimized consumers can use `TrustedLen` when the source is trusted length.

## Risks
- Budget `n` must remain synchronized with all consuming methods, including short-circuit folds.
- Reverse methods rely on `ExactSizeIterator` to trim the tail outside the take window.
- `Take<RepeatWith>` must not implement double-ended iteration because generated values cannot be replayed in reverse without storage.
- Trusted random-access fast paths must not access beyond either `n` or the source size.

## Test/build signals
- Tests should cover zero take, overlong take, nth/advance behavior, reverse exact-size sources, repeat/repeat_with special impls, trusted random-access fold paths, and size hints.
- Build signals include stable feature attributes and specialization of `SpecTake`.
