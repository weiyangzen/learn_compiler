# Research: sources/rust/library/core/src/iter/adapters/inspect.rs

## Purpose
Implements `Inspect<I, F>`, the adapter behind `Iterator::inspect`, invoking a closure with a reference to each yielded item while passing items through unchanged.

## Important APIs/data structures
- `Inspect<I, F> { iter, f }` stores source and side-effect closure.
- `do_inspect` applies the closure to an optional item by reference and returns the same option.
- `inspect_fold` and `inspect_try_fold` preserve inspection behavior in folded traversal.
- Implements `Iterator`, `DoubleEndedIterator`, `ExactSizeIterator`, `FusedIterator`, `TrustedFused`, `SourceIter`, and `InPlaceIterable`.

## Control flow
- `next` and `next_back` fetch an item from the corresponding end, inspect it if present, and return it.
- Fold variants inspect before passing each item to the downstream fold.
- Size and length methods forward to the source iterator.

## Dependencies
- Uses `fmt`, core iterator marker traits, `Try`, `NonZero`, and in-place iteration traits.

## Integration points
- Re-exported as `Inspect`.
- Used by debugging and side-effect iterator chains while preserving source cardinality.
- In-place collection can see through it via `SourceIter` and `InPlaceIterable`.

## Risks
- Closure side effects must occur in the same order as item consumption, including reverse and fold paths.
- Panics in the inspection closure leave the underlying iterator in an unspecified but memory-safe state.
- `Inspect` preserves length/trusted fused traits only when the source supports the relevant contracts.

## Test/build signals
- Tests should compare `next`, `next_back`, `fold`, and `try_fold` side-effect order.
- Build signals are straightforward trait impl checks and in-place marker propagation.
