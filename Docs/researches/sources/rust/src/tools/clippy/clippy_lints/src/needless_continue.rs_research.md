# Research: sources/rust/src/tools/clippy/clippy_lints/src/needless_continue.rs

## Purpose
Implements `NEEDLESS_CONTINUE`, warning when `continue` statements in loops are redundant or can be removed by restructuring `if`/`else` code.

## Important APIs/Data Structures
`LintType` distinguishes continue-in-else and continue-in-then cases. `LintData` carries the if expression, condition, blocks, statement index, and loop block for suggestion construction. Helpers analyze loop forms, if expressions, labels, last statements, and snippet shaping.

## Control Flow
`check_expr` skips macro expansion contexts and calls `check_and_warn`. The lint recognizes `for`, `while`, `while let`, and `loop` bodies. It detects `else { continue }`, `if { continue } else { ... }`, and final loop `continue` expressions. Suggestions either drop the else and merge following loop code into the then block or remove the final continue.

## Dependencies
Uses Clippy higher-level loop/if extraction, source snippets, indentation helpers, HIR labels, type checking for match unit/never results, expansion metadata, and diagnostics.

## Integration Points
Registered as a late expression lint. It includes local unit tests for `erode_from_back`, a helper used while constructing merged-code help.

## Risks
Suggestion text is complex and context-sensitive; preserving indentation and comments is hard. Label comparison is necessary to avoid changing control flow. Some diagnostics use help text rather than direct edits.

## Test/Build Signals
Tests should cover all loop forms, labeled and unlabeled continues, continue in then/else, final statements, matches and nested ifs, loop expressions with block exprs, macro expansions, comments, and the helper unit tests.
