# Research: sources/rust-clippy/clippy_lints/src/misc.rs

## Purpose
Collects three late lints: `SHORT_CIRCUIT_STATEMENT`, `USED_UNDERSCORE_BINDING`, and `USED_UNDERSCORE_ITEMS`. These detect boolean short-circuit expressions used as statements and uses of single-underscore-prefixed locals, fields, methods, functions, or struct items.

## Important APIs/Data Structures
The pass is `LintPass`. Helpers are `used_underscore_items`, `used_underscore_binding`, and `is_used`. Diagnostics use `span_lint_hir_and_then` for short-circuit suggestions and `span_lint_and_then` for underscore notes.

## Control Flow
`check_stmt` identifies semicolon statements that are binary `&&` or `||`, not from expansions, and suggests `if condition { body; }`, negating the condition for `||`. `check_expr` skips external macros, desugarings, and automatically derived code, then delegates to underscore checks. Item use detection handles calls, method calls, and struct expressions. Binding detection handles local paths and field access, verifies the use is meaningful through `is_used`, and checks lint allowance at both use and definition HIR IDs.

## Dependencies
The file relies on rustc HIR expression kinds, Clippy suggestion utilities, macro/desugaring filtering, `SpanlessEq`, parent expression traversal, and type information for fields.

## Integration Points
It registers one pass containing all three lints. It integrates with Clippy's allow/fulfillment logic so local allowances on either the use or definition can suppress `USED_UNDERSCORE_BINDING`.

## Risks
The underscore lints are heuristic around desugarings and macros and explicitly avoid those contexts. `is_used` follows assignment parents recursively and may miss unusual value-use contexts. The short-circuit rewrite can depend on snippet quality and expression side effects, although it preserves short-circuit behavior.

## Test/Build Signals
Tests should cover statement `&&`/`||` rewrites, single and double underscore names, field names, local item uses, foreign/non-local items, derives, macros, and lint allowances on both definition and use sites.
