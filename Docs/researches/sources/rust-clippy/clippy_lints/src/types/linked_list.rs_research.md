# Research: sources/rust-clippy/clippy_lints/src/types/linked_list.rs

## Purpose
Implements `LINKEDLIST`, warning on use of `std::collections::LinkedList` in type positions.

## Important APIs/Data Structures
`check` takes the HIR type and resolved `DefId` and checks the `LinkedList` diagnostic item.

## Control Flow
If the type resolves to `LinkedList`, the function emits a help message suggesting `VecDeque`; otherwise it returns false.

## Dependencies
Uses rustc diagnostic item lookup and `span_lint_and_help`.

## Integration Points
Called by `types/mod.rs` during non-body path type checks when type-changing lints are allowed.

## Risks
The lint is intentionally opinionated and can flag legitimate linked-list use cases such as frequent list splicing.

## Test/Build Signals
UI tests should cover direct and nested `LinkedList` type use plus cases suppressed by exported API or trait-impl context.
