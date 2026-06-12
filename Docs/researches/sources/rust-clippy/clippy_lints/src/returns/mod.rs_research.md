# Research: sources/rust-clippy/clippy_lints/src/returns/mod.rs

## Purpose
This file declares and dispatches the return-related lints: `LET_AND_RETURN`, `NEEDLESS_RETURN`, and `NEEDLESS_RETURN_WITH_QUESTION_MARK`.

## Important APIs/Data Structures
The module declares three lint constants and a `Return` lint pass. It includes submodules `let_and_return`, `needless_return`, and `needless_return_with_question_mark`.

## Control Flow
The `LateLintPass` implementation delegates by callback type: `check_stmt` calls `needless_return_with_question_mark::check_stmt`, `check_block` calls `let_and_return::check_block`, and `check_fn` calls `needless_return::check_fn`.

## Dependencies
This file uses rustc HIR function/block/body/statement types, late lint context, span and local def-id types, and `declare_lint_pass`. Detailed logic lives in the submodules.

## Integration Points
It is the public integration point for the returns lint family. Other Clippy registration code can register `Return` once and receive all three diagnostics through the callback dispatcher.

## Risks
The main risk is callback coverage: each helper depends on being called at the correct traversal phase. Lint group comments note that `NEEDLESS_RETURN` has special `#[expect]` handling that must stay aligned if lint grouping changes.

## Test/Build Signals
Tests should verify that all three lints trigger through the single `Return` pass and that allow/expect attributes apply correctly. Build signals include callback signature changes in `LateLintPass` or module path changes.
