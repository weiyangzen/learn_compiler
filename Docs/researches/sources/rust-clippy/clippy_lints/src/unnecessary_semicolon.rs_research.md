# Research: sources/rust-clippy/clippy_lints/src/unnecessary_semicolon.rs

## Purpose
Defines `UNNECESSARY_SEMICOLON`, suggesting removal of semicolons after unit-valued `if` or `match` statements.

## Important APIs/Data Structures
`UnnecessarySemicolon` stores a stack of last statements and block-unit status; helpers `handle_block` and `is_last_in_block` track expressionless blocks.

## Control Flow
Block hooks push/pop the final statement context. `check_stmt` matches semicolon statements containing unit `if` or normal/postfix `match`, verifies attributes and edition/lifetime safety, checks final-statement block type, then suggests deleting the semicolon span.

## Dependencies
Uses HIR block/statement/expression types, edition checks, feature flags, `leaks_droppable_temporary_with_limited_lifetime`, and diagnostics.

## Integration Points
Registered as a late pass with both pre- and post-block hooks to maintain stack state.

## Risks
Removing a final semicolon can change temporary drop timing before Rust 2024 or change block type when the surrounding block is not unit; those cases are guarded.

## Test/Build Signals
Test non-final and final `if`/`match`, loops ignored, attributes, edition 2021 temporary lifetimes, non-unit blocks, macro spans, and machine-applicable deletions.
