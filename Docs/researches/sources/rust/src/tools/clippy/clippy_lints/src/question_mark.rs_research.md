# Research: sources/rust/src/tools/clippy/clippy_lints/src/question_mark.rs

## Purpose
Implements the `QUESTION_MARK` lint and wires in `MANUAL_LET_ELSE`, detecting `Option`/`Result` control-flow patterns that can be expressed with the `?` operator. It covers `let ... else`, `if x.is_none()/is_err()`, `if let Some/Ok/Err`, and two-arm `match` forms.

## Important APIs/Data Structures
`QuestionMark` stores MSRV, `matches_for_let_else` behavior, try-block depth, and inferred-return-closure depth. `IfBlockType`, `TryMode`, and `IfLetOrMatchThen` classify recognized patterns. Key helpers include `check_let_some_else_return_none`, `check_is_none_or_err_and_early_return`, `check_if_let_some_or_err_and_early_return`, `check_if_try_match`, `expr_return_none_or_err`, and `find_try_mode`.

## Control Flow
The `LateLintPass` checks statements for `let ... else` rewrites and expressions for `if`, `if let`, and `match` rewrites. It skips const contexts, try blocks, scopes where `QUESTION_MARK_USED` is not allowed, and MSRVs before `?`. Body and block hooks maintain try-block state; expression hooks track inferred-return closures to avoid ambiguous `Err(x.into())` rewrites.

## Dependencies
Uses `clippy_config` MSRV and match behavior, many `clippy_utils` HIR/source/type helpers, rustc HIR lang items for `Option`/`Result`, and type checking for `Try`, copy semantics, and local-use analysis.

## Integration Points
Registered as `QuestionMark => [MANUAL_LET_ELSE, QUESTION_MARK]`. It coordinates with `question_mark_used.rs` by checking whether `QUESTION_MARK_USED` is allowed before suggesting `?`, and calls the manual-let-else helper generated for the pass.

## Risks
Main risks are semantic changes around moves, borrows, `ref` bindings, non-`Copy` locals used later, comments/cfg in removed spans, try blocks, and inferred closure return types. The lint is intentionally conservative around these cases.

## Test/Build Signals
Useful tests cover `question_mark`, `manual_let_else`, `question_mark_used` suppression, MSRV gating, try blocks, comments/cfg, by-reference patterns, `Into` conversions, and inferred-return closures. Build breaks are likely if rustc HIR lang-item or pattern APIs change.
