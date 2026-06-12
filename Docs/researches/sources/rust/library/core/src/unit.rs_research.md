# Research: sources/rust/library/core/src/unit.rs

## Purpose

This file implements small pieces of behavior specific to the unit type `()`: collecting iterators of unit values and identifying unit through an internal specialization trait.

## Important APIs and Data Structures

- `impl FromIterator<()> for ()` collapses any iterator of unit items into a single unit value.
- `pub(crate) trait IsUnit` exposes `fn is_unit() -> bool`.
- The default specialized implementation returns false for all `T: ?Sized`.
- The concrete implementation for `()` returns true.

## Control Flow

`FromIterator<()> for ()` consumes the input iterator and calls `for_each` with a closure that destructures each item as `()`, discarding all elements. `IsUnit::is_unit` is resolved through specialization: generic types use the default false implementation, while `()` uses the specific true implementation.

## Dependencies

This file depends on `FromIterator` from the prelude/core iterator infrastructure and on Rust specialization for the `default fn` implementation.

## Integration Points

Collecting into `()` enables patterns such as collecting `Iterator<Item = Result<(), E>>` into `Result<(), E>`, where only errors matter. `IsUnit` is an internal helper that lets other core code branch on whether a generic type is exactly unit.

## Risks

The `FromIterator` implementation must consume the iterator for side effects even though the result is always unit. The specialization-based `IsUnit` trait is internal and depends on unstable specialization behavior; expanding its use can create coherence or inference surprises if not kept narrow.

## Test and Build Signals

Tests should confirm that collecting unit items consumes all elements, preserves short-circuit behavior when wrapped by higher-level adapters such as `Result`, and that `IsUnit` returns true only for `()`. Build success is also a specialization/coherence signal.
