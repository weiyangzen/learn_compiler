# Research: sources/rust/src/tools/clippy/clippy_lints/src/returns/mod.rs

## Purpose
Defines the combined return-related lint pass `Return` and declares `LET_AND_RETURN`, `NEEDLESS_RETURN`, and `NEEDLESS_RETURN_WITH_QUESTION_MARK`.

## Important APIs/Data Structures
The module reexports three submodules: `let_and_return`, `needless_return`, and `needless_return_with_question_mark`. `Return` is the lint pass registered by `declare_lint_pass`.

## Control Flow
`check_stmt` delegates to `needless_return_with_question_mark::check_stmt`. `check_block` delegates to `let_and_return::check_block`. `check_fn` delegates to `needless_return::check_fn`.

## Dependencies
Uses rustc HIR function/block/statement callbacks and lint pass declarations. The substantive logic lives in sibling files.

## Integration Points
This is the integration hub that groups the three lints under one pass while preserving separate lint identities and documentation.

## Risks
Delegation order matters because statement, block, and function callbacks see overlapping syntax. Changes to lint groups must respect comments in `needless_return` around `#[expect]` handling.

## Test/Build Signals
Tests should ensure all three lints are registered, can be allowed/expected individually, and still fire through the combined `Return` pass after module or lint group changes.
