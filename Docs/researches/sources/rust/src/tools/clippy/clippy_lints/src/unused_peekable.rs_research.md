# Research: sources/rust/src/tools/clippy/clippy_lints/src/unused_peekable.rs

## Purpose
This file implements the `UNUSED_PEEKABLE` nursery lint, which warns when a `Peekable` iterator is created and bound locally but no `peek`, `peek_mut`, `next_if`, or `next_if_eq` style operation is used.

## Important APIs/Data Structures
- `UnusedPeekable` is a late lint pass over blocks.
- `PeekableVisitor` scans uses of a specific binding after the declaration.
- `arg_is_mut_peekable` recognizes `Peekable` values behind mutable references.

## Control Flow
`check_block` ignores blocks returning a `Peekable`. For each local `let` binding initialized with a non-expanded `Peekable`, it scans later statements and the final block expression. `PeekableVisitor` walks expression parents for the binding and breaks when it sees a meaningful peekable use, a mutable escape to an unknown function, or another use that may consume or mutate it; if no such use is found, it emits a help message to remove `.peekable()`.

## Dependencies
The implementation uses HIR visitors, parent iteration, type diagnostics for `IterPeekable` and `Iterator`, `IntoIterator` lang item detection, `peel_and_count_ty_refs`, and Clippy helpers for local resolution and function IDs.

## Integration Points
The lint runs as a late pass after type checking so it can identify the `std::iter::Peekable` diagnostic item. It relies on HIR parent relationships to reason about whether a use is a for-loop desugar, an iterator method, a peekable method, or an escaping mutable argument.

## Risks
The analysis is conservative but local to a block. It may miss interprocedural misuse, and parent-shape changes in HIR could alter escape detection. The lint avoids final-statement-only cases and returned `Peekable`s to reduce false positives.

## Test/Build Signals
Tests should include direct peek calls, mutable borrows into helper functions, by-ref chains, for-loop use, plain iteration without peek, returned `Peekable`s, and macro-expanded code. Compile failures would most likely reflect rustc HIR parent or diagnostic item changes.
