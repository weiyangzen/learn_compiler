# Research: sources/rust/library/core/src/iter/traits/double_ended.rs

## Purpose
This file defines `DoubleEndedIterator`, the iterator extension trait for consuming items from the back as well as the front.

## Important APIs/data structures
- Required method: `next_back`.
- Provided methods: `advance_back_by`, `nth_back`, `try_rfold`, `rfold`, and `rfind`.
- `DoubleEndedIterator for &mut I` forwards calls to the underlying iterator.
- `DoubleEndedIteratorRefSpec` specializes reverse folds for sized underlying iterators.

## Control flow
The default `advance_back_by` repeatedly calls `next_back` up to `n` times and returns the remaining nonzero count if exhausted early. `nth_back` skips `n` back items, then returns the next back item. `try_rfold` and `rfold` loop from the back, with `try_rfold` short-circuiting via `Try`. `rfind` builds a reverse fold that breaks on the first predicate match from the back.

## Dependencies
The file uses `marker::Destruct`, `num::NonZero`, and `ops::{ControlFlow, Try}`. It depends on `Iterator` as the supertrait and uses the `impl_fold_via_try_fold!` macro for specialized forwarding.

## Integration points
Many adapters and sources implement this trait to enable `rev`, `next_back`, `rfold`, and efficient reverse traversal. The `&mut I` impl allows borrowed iterators to retain double-ended behavior when passed through generic code.

## Risks
Front and back iteration must operate on the same remaining sequence and must not cross. Default methods are correct but may be inefficient for iterators that can skip from the back faster. Short-circuiting reverse folds must leave unconsumed items available in the correct state.

## Test/build signals
Tests should cover interleaved `next`/`next_back`, residual values from `advance_back_by`, `nth_back` exhaustion, right-associative `rfold` behavior, `try_rfold` short-circuit state preservation, `rfind` predicate order, and forwarding through `&mut` references.
