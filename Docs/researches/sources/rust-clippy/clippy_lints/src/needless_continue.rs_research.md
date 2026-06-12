# Research: sources/rust-clippy/clippy_lints/src/needless_continue.rs

## Purpose
Implements `NEEDLESS_CONTINUE`, a pedantic lint that removes redundant `continue` expressions at the end of loops or restructures loop-internal `if/else` branches where `continue` makes nesting harder to read.

## Important APIs/Data Structures
Important helpers include `with_loop_block`, `with_if_expr`, `needless_continue_in_else`, `is_first_block_stmt_continue`, `compare_labels`, `check_last_stmt_in_expr`, `check_last_stmt_in_block`, and `check_and_warn`. `LintType` distinguishes continue-in-else versus continue-in-then cases, and `LintData` carries spans/blocks for suggestion construction.

## Control Flow
`check_expr` avoids macro-originated expressions, then `check_and_warn` recognizes loop bodies for `for`, `while`, `while let`, and plain `loop`. It scans statements and trailing expressions for `if` expressions with else branches. If the else branch starts with a matching `continue`, it suggests dropping the else and merging following loop code into the then block. If the then branch starts with a matching `continue`, it suggests dropping the else clause. If no such branch lint was emitted, it checks for redundant final continues in blocks, ifs, matches with unit/never type, and nested blocks.

## Dependencies
The lint depends on Clippy higher-level loop/if desugaring helpers, rustc labels and loop sources, type checking for match result types, source snippets, indentation helpers, and HIR diagnostics.

## Integration Points
Registered with `declare_lint_pass!(NeedlessContinue => [NEEDLESS_CONTINUE])`. It integrates with source formatting helpers to produce explanatory help rather than direct machine-applicable rewrites for larger restructurings.

## Risks
Suggestions are complex and text-based, especially when merging code after an if into a branch. Label matching is essential to avoid changing control flow. The lint avoids macro expansions but still must handle desugared loops.

## Test/Build Signals
Tests should cover final continues, labeled loops, mismatched labels, continue in then/else blocks, matches ending in continue, loops with trailing expressions, for/while/while-let desugarings, indentation, comments, and the local `erode_from_back` unit tests.
