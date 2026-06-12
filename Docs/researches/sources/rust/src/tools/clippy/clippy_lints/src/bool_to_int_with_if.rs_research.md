# Research: sources/rust/src/tools/clippy/clippy_lints/src/bool_to_int_with_if.rs

## Purpose
This file implements `BOOL_TO_INT_WITH_IF`, suggesting `T::from(condition)` for `if` expressions that map a boolean to integer `1` or `0`.

## Important APIs/Data Structures
The pass is declared with `declare_lint_pass!`. Helper `as_int_bool_lit` recognizes branch blocks whose tail expression is integer literal `0` or `1`.

## Control Flow
`check_expr` matches non-expanded `if` expressions with both branches, extracts the branch boolean values, rejects same-valued branches and const contexts, determines the branch type, and builds a suggestion. If the `then` branch is `0` and else is `1`, it negates the condition. It adds notes that `as` or `.into()` may also work.

## Dependencies
It depends on Clippy diagnostics, suggestions, higher-level HIR `if` extraction, const-context and else-clause helpers, comment detection, rustc AST integer literals, HIR expressions, and applicability.

## Integration Points
The lint runs as a late pass with type information and is intentionally separate from broader boolean simplification lints.

## Risks
Suggestions are suppressed in const contexts because `From<bool>` may not be const. Comments reduce applicability. Else-clause wrapping must preserve syntax.

## Test/Build Signals
Tests should cover `1/0`, `0/1`, non-binary integers, const contexts, else-if positions, comments, macro expansions, and target integer types.
