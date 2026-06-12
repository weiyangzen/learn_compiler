# Research: sources/rust-clippy/clippy_lints/src/question_mark.rs

## Purpose
This file implements the `QUESTION_MARK` style lint and also wires in `MANUAL_LET_ELSE`. It finds `Option` and `Result` control-flow patterns that can be simplified with `?`, including `if x.is_none() { return None; }`, `if let Some(v) = opt { ... } else { return None; }`, two-arm `match` unwrap/early-return patterns, and `let ... else` forms.

## Important APIs/Data Structures
`QuestionMark` stores the configured MSRV, the `matches_for_let_else` behavior, a try-block depth stack, and an inferred-return-closure counter. `IfBlockType`, `TryMode`, and `IfLetOrMatchThen` model recognized syntax families. Key helpers include `check_let_some_else_return_none`, `check_is_none_or_err_and_early_return`, `check_if_let_some_or_err_and_early_return`, `check_if_try_match`, `expr_return_none_or_err`, and `find_try_mode`.

## Control Flow
The `LateLintPass` checks statements for `let...else` rewrites and expressions for `if`, `if let`, and `match` rewrites. It skips const contexts, try blocks, disallowed `QUESTION_MARK_USED` scopes, and too-old MSRVs. Body/block hooks maintain try-block nesting, and expression hooks track inferred-return closures to avoid ambiguous `Err(x.into())` suggestions.

## Dependencies
It depends heavily on `clippy_utils` HIR helpers, source snippets, suggestions, MSRV checks, type/trait checks, and local-use analysis. It also uses rustc HIR, lang items for `Option`/`Result`, and type information.

## Integration Points
The pass is registered as `QuestionMark => [MANUAL_LET_ELSE, QUESTION_MARK]`. It coordinates with `question_mark_used.rs` by suppressing suggestions where use of `?` is forbidden. It calls `self.check_manual_let_else`, which is supplied by the manual-let-else integration.

## Risks
The main risks are semantic changes around borrowing, moved locals, `Into` ambiguity, comments/cfg in rewritten spans, and try-block behavior. The implementation is intentionally conservative for non-`Copy` values, refs in patterns, const contexts, macro spans, and inferred return closures.

## Test/Build Signals
Useful signals are UI tests covering `question_mark`, `manual_let_else`, try blocks, MSRV gating, `QUESTION_MARK_USED` suppression, comments/cfg preservation, by-ref patterns, and inferred closure return types. Build failures would likely appear around rustc HIR/lang-item API changes.
