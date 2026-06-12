# Research: sources/rust-clippy/clippy_lints/src/manual_take.rs

## Purpose
Implements `MANUAL_TAKE`, detecting a narrow boolean manual `mem::take` pattern.

## Important APIs/Data Structures
`ManualTake` stores MSRV. Helper `as_const_bool` extracts boolean literals.

## Control Flow
`check_expr` matches `if cond { cond = false; true_or_false } else { opposite }`, where `cond` and the assignment target are the same path and code is not from an external macro. It requires `std` or `core`, MSRV `MEM_TAKE`, and boolean branch values that differ. The suggestion is `std_or_core::mem::take(&mut cond)`, optionally negated if the original branch returned `false` when the condition was true.

## Dependencies
Uses HIR if/block/assignment matching, `SpanlessEq`, literal parsing, source snippets, `std_or_core`, external macro checks, and MSRV.

## Integration Points
Standalone late lint over expressions. It integrates with std/core path selection.

## Risks
The lint only handles bools and a very specific shape. It avoids more general `Default` replacement cases that could be harder to prove equivalent.

## Test/Build Signals
Tests should cover both branch polarity orders, macro suppression, missing std/core, MSRV, mismatched assignment target, non-bool patterns, and snippet contexts.
