# Research: sources/rust-clippy/clippy_lints/src/methods/clear_with_drain.rs

## Purpose
Detects `drain(..)` or `drain()` calls used only to clear collections and suggests `clear()`.

## Important APIs/Data Structures
The entry point is `check`. Constants `ACCEPTABLE_TYPES_WITH_ARG` and `ACCEPTABLE_TYPES_WITHOUT_ARG` list collection diagnostic symbols. Helpers `match_acceptable_type` and `suggest` validate receiver types and emit diagnostics.

## Control Flow
If a drain argument exists, the lint checks for `Vec`/`VecDeque` and confirms the argument is a full range over the receiver. If no argument exists, it checks types such as `BinaryHeap`, `HashMap`, and `HashSet`. String is handled specially as a lang item. Valid cases emit `clear()` over the method-call span.

## Dependencies
Uses `clippy_utils` diagnostics, diagnostic symbols, full-range detection, and `MaybeDef`. Rustc HIR/type APIs inspect receiver paths and ADT names.

## Integration Points
Called by the methods dispatcher for `drain` method calls under `CLEAR_WITH_DRAIN`.

## Risks
The lint must ensure the drain iterator is not consumed for values; dispatch context should only call it for suspicious standalone use. Type lists must stay current with collection APIs.

## Test/Build Signals
Tests should cover `Vec`, `VecDeque`, `String`, `HashMap`, `HashSet`, `BinaryHeap`, full and partial ranges, receiver references, and non-clearing uses.
