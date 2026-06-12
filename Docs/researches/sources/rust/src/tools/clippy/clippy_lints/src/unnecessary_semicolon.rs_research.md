# Research: sources/rust/src/tools/clippy/clippy_lints/src/unnecessary_semicolon.rs

## Purpose
This lint detects unnecessary semicolons after `if` and normal/postfix `match` expressions that evaluate to unit.

## Important APIs/Data Structures
The pass is `UnnecessarySemicolon { last_statements }`. `last_statements` tracks the last statement in expressionless blocks and whether the block's type is unit.

## Control Flow
`check_block` and `check_block_post` push/pop last-statement context for expressionless blocks. `check_stmt` matches semicolon statements wrapping `if` or eligible `match` expressions typed as unit, checks statement attributes and block-tail type safety, suppresses edition <= 2021 cases where removing the semicolon could alter temporary lifetimes, and suggests deleting the semicolon span.

## Dependencies
It depends on rustc HIR block/statement typing, match-source classification, edition data, feature flags for statement expression attributes, `leaks_droppable_temporary_with_limited_lifetime`, and Clippy diagnostics.

## Integration Points
This standalone `LateLintPass` is stateful across block enter/exit hooks. It relies on traversal order to keep `last_statements` aligned with nested blocks.

## Risks
Removing semicolons can change block expression type or temporary lifetime in older editions, so the helper has several suppression checks. Incorrect stack maintenance would create false positives on nested blocks.

## Test/Build Signals
Tests should cover `if;`, `match;`, loops skipped, tail statement in unit and non-unit blocks, statement attributes, edition 2021 temporary lifetime behavior, edition 2024 behavior, and macro spans. Build risk is moderate around lifetime helper and HIR traversal APIs.
