# Research: sources/rust-clippy/clippy_lints/src/returns/needless_return_with_question_mark.rs

## Purpose
This file implements `NEEDLESS_RETURN_WITH_QUESTION_MARK`, which removes `return` from non-final statements shaped like `return Err(...)?;` where `?` already causes early return.

## Important APIs/Data Structures
The main entry point is `check_stmt`. `peel_async_body` unwraps async function body structure, and `stmt_needs_never_type` detects cases where the `return` expression's never type is required for coercion.

## Control Flow
`check_stmt` looks for a semicolon statement whose expression is `return <try-desugared match>`. It follows the desugaring down to `Err(...)`, ensures the statement is not final in the body, excludes let-else bodies, proc macros, and never-to-any adjustment cases, then suggests deleting only the `return` prefix span.

## Dependencies
It uses Clippy diagnostics, proc-macro and let-else helpers, rustc HIR match-source and node traversal, `ResultErr` lang item recognition, type adjustments, and source-map spans.

## Integration Points
`returns/mod.rs` calls this helper from `check_stmt`. It complements `needless_return.rs`, which handles final-position returns.

## Risks
The HIR pattern depends on current `?` desugaring. Removing `return` from final statements or coercion-sensitive contexts can fail to compile, so those are explicitly rejected.

## Test/Build Signals
Tests should cover `return Err(..)?;` in middle and final positions, async functions, let-else blocks, `try_err` interactions, never-type coercions, macro spans, and non-`Err` try expressions. Build risks include try desugaring shape changes.
