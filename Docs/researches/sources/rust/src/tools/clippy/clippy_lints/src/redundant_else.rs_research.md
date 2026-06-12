# Research: sources/rust/src/tools/clippy/clippy_lints/src/redundant_else.rs

## Purpose
Implements `REDUNDANT_ELSE`, identifying `else` branches that can be moved out because the preceding `if`/`else if` branch always breaks control flow.

## Important APIs/Data Structures
`BreakVisitor` determines whether a block, statement, or expression always breaks via `return`, `break`, `continue`, full breaking matches, or full breaking `if` expressions. `extract_else_block` and `make_sugg` build reindented replacement text.

## Control Flow
`check_stmt` only considers whole-statement `if` expressions with an `else`. It follows `else if` chains, requiring each then-branch to break, rejects chains ending with `else if` without final `else`, then suggests removing the `else` wrapper.

## Dependencies
Uses rustc AST early linting, AST visitors, Clippy source snippet and indentation helpers, and diagnostic suggestions.

## Integration Points
Runs as an `EarlyLintPass`, before type checking. It only reasons syntactically about control-flow-breaking expressions.

## Risks
Loops are ignored for simplicity. Suggestions become less certain if the moved else block contains local bindings or macro calls. Formatting and comments around braces can affect readability.

## Test/Build Signals
Tests should cover returns/breaks/continues, match arms, nested `else if`, loops not treated as breaking, macro spans, local bindings in else blocks, and indentation preservation.
