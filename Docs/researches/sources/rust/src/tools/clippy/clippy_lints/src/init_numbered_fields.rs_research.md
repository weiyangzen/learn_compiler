# Research: sources/rust/src/tools/clippy/clippy_lints/src/init_numbered_fields.rs

## Purpose
This file implements `INIT_NUMBERED_FIELDS`, suggesting tuple constructor syntax instead of tuple-struct field initializer syntax like `Tuple { 0: a, 1: b }`.

## Important APIs/Data Structures
`NumberedFields` is a `LateLintPass`. The checker collects `(field_index, expr_span)` pairs, tracks whether field expressions can have side effects, and builds a tuple-constructor suggestion from path and expression snippets.

## Control Flow
`check_expr` matches struct literals with at least one field and no base initializer. It identifies tuple-struct syntax by checking whether the first field name starts with a digit, skips type aliases/associated types and macro-expanded code, parses all field names as indices, and permits reordering only when expressions are side-effect-free or already sorted. It then suggests `Path(expr0, expr1, ...)`.

## Dependencies
The module depends on HIR struct expressions, path resolution, side-effect detection, source snippets with syntax context, and diagnostics.

## Integration Points
This standalone style lint targets tuple struct initialization syntax and avoids forms that cannot be represented as constructor calls, such as type aliases.

## Risks
Reordering tuple fields can change evaluation order, so side-effectful expressions must already be sorted. The syntax macros use for all struct types is skipped to avoid breaking generated code.

## Test/Build Signals
Tests should cover sorted and unsorted numbered fields, side-effectful field expressions, type aliases, base initializers, macro-generated code, sparse field order, and snippet formatting.
