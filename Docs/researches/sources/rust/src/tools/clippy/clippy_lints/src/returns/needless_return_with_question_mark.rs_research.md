# Research: sources/rust/src/tools/clippy/clippy_lints/src/returns/needless_return_with_question_mark.rs

## Purpose
Implements `NEEDLESS_RETURN_WITH_QUESTION_MARK`, detecting middle-of-block `return Err(...)?;` where the `return` can be removed.

## Important APIs/Data Structures
`check_stmt` recognizes the desugared `?` match over an `Err` constructor. `peel_async_body` unwraps async function body wrappers. `stmt_needs_never_type` detects cases relying on `return`'s never type.

## Control Flow
The check matches semicolon statements containing `return` of a try-desugared `Err(...) ?`, verifies it is not the final statement, not inside `let else`, not from macros/proc macros, and not needed for never-to-any coercion. It then suggests deleting the `return` prefix.

## Dependencies
Uses rustc HIR try-desugar match sources, lang item `ResultErr`, type adjustments, body ownership lookup, and Clippy helpers for proc macros and let-else contexts.

## Integration Points
Called by `returns/mod.rs` on every statement and emits under `NEEDLESS_RETURN_WITH_QUESTION_MARK`.

## Risks
Final statements, async body wrappers, `let else`, and never type coercions can make removal invalid. The lint relies on current HIR shape for `Err(...)?`.

## Test/Build Signals
Tests should cover middle and final statements, async functions, `let else`, never coercions, `try_err` interactions, macro/proc-macro spans, and HIR desugaring changes for `?`.
