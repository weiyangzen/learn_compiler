# Research: sources/rust-clippy/clippy_lints/src/operators/op_ref.rs

## Purpose
Detects needless references around operands to arithmetic, bitwise, and comparison operators when direct values satisfy the required trait implementation.

## Important APIs/Data Structures
`check` maps each operator to its language trait and whether references are required. `in_impl` detects current trait impl context. `are_equal` compares HIR and middle types.

## Control Flow
The lint examines `&lhs op &rhs`, `&lhs op rhs`, and `lhs op &rhs`. It skips literals and trait impl contexts where references may be part of the implemented signature, then uses copy-ness and trait implementation checks to suggest removing one or both borrows.

## Dependencies
Uses lang items for operator traits, `implements_trait`, `is_copy`, `get_enclosing_block`, HIR trait path inspection, type queries, snippets, and diagnostics.

## Integration Points
Called for non-expanded binary expressions from `operators/mod.rs`, except cases involving macro-generated negation operands.

## Risks
Overloaded operators and impl contexts make reference removal subtle. Suggestions rely on trait availability after dereferencing.

## Test/Build Signals
Tests should cover comparisons, arithmetic traits, one-sided and two-sided borrows, non-copy operands, literals, trait impl bodies, and generic associated types.
