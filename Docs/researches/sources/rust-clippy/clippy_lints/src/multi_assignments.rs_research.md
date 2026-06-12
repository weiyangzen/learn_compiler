# Research: sources/rust-clippy/clippy_lints/src/multi_assignments.rs

## Purpose
Implements `MULTI_ASSIGNMENTS`, a suspicious lint warning on nested assignments such as `a = b = c`, which can confuse programmers from languages where assignment returns the assigned value.

## Important APIs/Data Structures
`MultiAssignments` is an early lint pass. `strip_paren_blocks` recursively removes parentheses and single-expression blocks so nested assignments hidden by superficial grouping are still detected.

## Control Flow
`check_expr` looks for an assignment expression and then inspects both its target and source after stripping parentheses/single-expression blocks. If either side is another assignment expression, it emits a lint on the outer assignment span.

## Dependencies
The lint depends only on rustc AST expression and statement kinds plus `span_lint`. It does not require type checking.

## Integration Points
It is registered with `declare_lint_pass!(MultiAssignments => [MULTI_ASSIGNMENTS])` and runs early over raw AST expressions.

## Risks
Because Rust assignment returns `()`, many nested assignments are already type errors; the lint primarily improves diagnostics/readability. The block stripping only handles a block containing exactly one expression statement.

## Test/Build Signals
Tests should cover assignment nested on the RHS, assignment nested on the LHS, parenthesized and block-wrapped assignments, normal assignments, and macro-generated code behavior.
