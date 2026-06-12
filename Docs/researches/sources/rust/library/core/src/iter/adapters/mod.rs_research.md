# Research: sources/rust/library/core/src/iter/adapters/mod.rs

## Purpose
Defines the iterator adapter module tree, re-exports adapter types/functions, and provides shared internal infrastructure for source extraction and `Try`-aware iteration processing.

## Important APIs/data structures
- Declares adapter submodules such as `map`, `filter`, `zip`, `flatten`, `take`, and `peekable`.
- Re-exports public and unstable adapter types including `Map`, `Filter`, `Flatten`, `StepBy`, `MapWindows`, `Intersperse`, `Zip`, and trusted random-access traits.
- Defines unsafe specialization trait `SourceIter` for reaching the original source in an adapter pipeline.
- Defines `GenericShunt<'a, I, R>` and `try_process` for converting iterators of `Try` values into iterators over successful outputs while recording residuals.

## Control flow
- Module-level exports wire child adapter implementations into the public iterator API.
- `try_process` constructs a `GenericShunt`, runs a closure over it, and converts either the collected value or recorded residual into the caller's `Try` output.
- `GenericShunt::next` uses `try_for_each(ControlFlow::Break)` to fetch one successful item.
- `GenericShunt::try_fold` stops and stores residual on the first `Try::Break`.

## Dependencies
- Uses `InPlaceIterable`, `NonZero`, `Try`, `Residual`, `FromResidual`, `ChangeOutputType`, and `ControlFlow`.
- Depends on all declared child adapter modules.

## Integration points
- Consumed by `iter/mod.rs`, which re-exports selected adapter APIs to users.
- `SourceIter` is implemented by many adapters in this work item and supports allocation/in-place collection internals.
- `try_process` supports fallible collection and similar iterator consumers that process `Result`/`Option`-like items.

## Risks
- `SourceIter::as_inner` is unsafe because implementers expose mutable access through an adapter pipeline; incorrect forwarding can break source state or in-place collection soundness.
- `GenericShunt` must record residuals exactly once and report empty size hints after a residual.
- Re-export stability attributes must match Rust's public API guarantees.

## Test/build signals
- Build catches missing module exports and feature-gate mismatches.
- Iterator/fallible-collection tests should exercise `try_process`, residual propagation, and `SourceIter`-backed in-place paths.
