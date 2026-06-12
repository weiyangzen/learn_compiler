# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/iter_with_drain.rs

## Purpose
Detects `drain(..)` over an entire `Vec` or `VecDeque` and suggests `into_iter()` where consuming iteration is likely clearer.

## Important APIs/Data Structures
The entry point is `check(cx, expr, recv, span, arg)`. It uses `is_range_full` to recognize full-range drain arguments and diagnostic names to recognize `Vec` and `VecDeque`.

## Control Flow
The function rejects field receivers, then checks the receiver's ADT diagnostic name. It requires the receiver expression to be a simple resolved path and the drain argument to cover the full range for that container. Matching cases emit `ITER_WITH_DRAIN` over the drain call span and suggest `into_iter()`.

## Dependencies
Uses Clippy diagnostics, full-range detection, symbols, HIR expressions, type-checking, and spans.

## Integration Points
Invoked from the methods lint machinery for `drain` calls. It depends on the caller providing the method span separately so only the method suffix is rewritten.

## Risks
The suggestion is `MaybeIncorrect` because `drain(..)` leaves the allocation available and borrows the collection, while `into_iter()` consumes it. Field receivers are skipped to avoid ownership or mutation surprises.

## Test/Build Signals
Tests should cover full-range and partial-range drain calls on `Vec`/`VecDeque`, field receivers, simple local receivers, and non-vector types.
