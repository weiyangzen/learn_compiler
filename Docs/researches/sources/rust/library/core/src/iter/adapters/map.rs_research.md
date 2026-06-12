# Research: sources/rust/library/core/src/iter/adapters/map.rs

## Purpose
Implements `Map<I, F>`, the adapter behind `Iterator::map`, lazily applying a closure to each item.

## Important APIs/data structures
- `Map<I, F> { iter, f }`; `iter` is `pub(crate)` for selected string split internals.
- `into_inner` returns the wrapped iterator for internal consumers.
- `map_fold` and `map_try_fold` compose mapping with fold callbacks.
- Implements forward, reverse, exact-size, fused, trusted fused, trusted length, trusted random-access, source extraction, and in-place iteration.

## Control flow
- `next` and `next_back` map items from the corresponding end.
- `try_fold`, `fold`, `try_rfold`, and `rfold` push the mapping operation into source folds.
- `__iterator_get_unchecked` maps the unchecked inner item.
- Size and length information forwards unchanged from the source.

## Dependencies
- Uses `try_get_unchecked` from `zip.rs`, trusted random-access traits, `Try`, `TrustedLen`, `TrustedFused`, and in-place iteration traits.

## Integration points
- Re-exported as `Map`.
- Used by `FlatMap` as the mapping stage before flattening.
- Included in `flatten.rs`'s `OneShot` propagation and in random-access optimized adapter chains.

## Risks
- `TrustedRandomAccessNoCoerce::MAY_HAVE_SIDE_EFFECT` is always `true` because the closure may execute user code; optimized consumers must preserve exactly-once access expectations.
- Reverse mapping order can surprise callers with stateful closures but is documented.
- Unsafe random-access forwarding depends on the wrapped iterator's trusted access contract.

## Test/build signals
- Tests should cover mapping order, reverse mapping, folded mapping, exact-size/fused behavior, and random-access optimized chains.
- Build signals include stable API attributes and unsafe marker trait obligations.
