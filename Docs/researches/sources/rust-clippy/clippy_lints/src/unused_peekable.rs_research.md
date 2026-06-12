# Research: sources/rust-clippy/clippy_lints/src/unused_peekable.rs

## Purpose
Implements the `UNUSED_PEEKABLE` nursery lint, warning when a local `Peekable` iterator is created but no `peek`, `peek_mut`, `next_if`, or `next_if_eq`-style operation is observed.

## Important APIs/Data Structures
`UnusedPeekable` is a late lint pass. `PeekableVisitor` carries the `LateContext` and target binding `HirId`; `arg_is_mut_peekable` recognizes mutable or direct `Peekable` arguments after reference peeling.

## Control Flow
`check_block` skips blocks returning a `Peekable`, then scans local bindings initialized to `IterPeekable`. For each candidate, `PeekableVisitor` walks subsequent statements and the block tail, breaking when it sees a real mutable use or a `Peekable` method and continuing through benign for-loop `IntoIterator` desugarings and `by_ref` chains.

## Dependencies
Uses `clippy_utils` type and resolution helpers, rustc HIR visitor APIs, `OnlyBodies`, diagnostic item `IterPeekable`, and mutability/type-reference peeling.

## Integration Points
Runs as a local block analysis lint in the late pass pipeline. It relies on rustc typeck results to distinguish `Peekable` from other iterators and to identify Iterator trait methods that should not count as custom mutable use.

## Risks
The local visitor is conservative: passing the iterator to unknown code or mutable references can suppress the lint, while unusual wrappers may evade recognition. Changes to `Peekable` method names, for-loop desugaring, or HIR parent chains can affect accuracy.

## Test/Build Signals
UI tests should cover direct unused bindings, `peek` variants, function arguments, mutable borrows, `by_ref`, for loops, block return values, macro spans, and shadowing. Build signals are late-lint compilation against current HIR visitor traits.
