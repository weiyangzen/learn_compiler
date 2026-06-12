# Research: sources/rust/src/tools/clippy/clippy_lints/src/misc.rs

## Purpose
Contains a late lint pass for three miscellaneous lints: `SHORT_CIRCUIT_STATEMENT`, `USED_UNDERSCORE_BINDING`, and `USED_UNDERSCORE_ITEMS`.

## Important APIs/Data Structures
The `LintPass` pass handles statements and expressions. `used_underscore_binding` detects local paths and field accesses with a single leading underscore. `used_underscore_items` detects calls, method calls, and struct literals referring to local underscore-prefixed items. `is_used` approximates rustc's unused-variable semantics.

## Control Flow
`check_stmt` looks for a semicolon statement whose expression is `&&` or `||`, then suggests an explicit `if`. `check_expr` skips external macros, desugarings, and derived code, then runs the underscore binding and item checks. The binding path tracks definition spans and respects local lint allowances.

## Dependencies
Uses HIR expressions/statements, rustc resolution (`Res`), Clippy diagnostics, suggestions, macro/derive filters, `SpanlessEq`, parent-expression lookup, and path helpers.

## Integration Points
Registered by `declare_lint_pass!(LintPass => [...])` as a late lint pass. It integrates with macro expansion metadata and lint-level allowance checks through `fulfill_or_allowed`.

## Risks
Use-vs-assignment classification is heuristic. Field handling deliberately excludes `PhantomData`. Macro/desugaring interactions are known weak points, and short-circuit suggestions must preserve expression context.

## Test/Build Signals
Tests should include short-circuit statements, expressions used as values, assignments to underscore locals, fields named with underscores, double-underscore names, external macros, derived code, local item calls, method calls, and struct construction.
