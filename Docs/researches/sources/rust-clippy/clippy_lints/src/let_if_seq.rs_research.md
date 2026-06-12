# Research: sources/rust-clippy/clippy_lints/src/let_if_seq.rs

## Purpose
`let_if_seq.rs` implements `USELESS_LET_IF_SEQ`. It detects a variable declaration followed immediately by an `if` that assigns to that variable, suggesting a single `let name = if ... { ... } else { ... };` expression.

## Important APIs/data structures
The stateless `LetIfSeq` pass examines adjacent statements in HIR blocks. `check_assign` validates that a block ends in assignment to the declared local and that earlier statements in the block do not use the local.

## Control flow
`check_block` checks every adjacent pair of statements and also the final statement plus block tail expression. `check_block_inner` requires a let binding without subpattern, a following `if`, no local use in the condition, a then-block assignment, no self-use in the assigned value, no interior mutability for the local type, and either an else-block assignment or a local initializer as default. It builds a placeholder-heavy suggestion preserving snippets for condition, assigned value, and default.

## Dependencies
The lint depends on HIR block/statement/expression structures, local-use visitor utilities, type freeze checks, source snippets, and diagnostics.

## Integration points
`lib.rs` registers `LetIfSeq` as a late pass. It is nursery-level and intentionally conservative around mutability and interior mutability.

## Risks
The suggestion can include placeholders for multi-statement branches and is not machine-applicable. The lint skips cases where the local is used in condition or assignment expressions but may not reason about all aliasing patterns.

## Test/build signals
Tests should cover declarations with and without initializers, else and no-else cases, multi-statement branches, local uses that suppress linting, interior mutability, mutable bindings, block tail expressions, and formatting. Build risks include HIR block APIs and `is_freeze`.
