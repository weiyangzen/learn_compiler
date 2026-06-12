# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/inline_const_as_literal.rs

## Purpose
This handler implements `inline_const_as_literal`, which evaluates a const item reference and replaces the reference with the rendered literal value when the const type is safe and representable as a scalar, string, char, tuple, array, or supported reference shape.

## Important APIs/Data Structures
- `inline_const_as_literal(acc, ctx)` is the assist entry point.
- `validate_type_recursively(ctx, ty_hir, refed, fuel)` limits supported const types before evaluation and rendering.
- HIR `ModuleDef::Const`, `Const::ty`, `Const::eval`, and `render` provide semantic evaluation.
- `HasCrate::krate` and display target selection ensure rendered values match the crate context.

## Control Flow
The assist looks for a path expression at the cursor and resolves it as a const definition. It obtains the const type and recursively validates it with a fuel limit of 20. References, arrays, tuples, and referenced slices are recursively inspected; final leaf types must be builtins, with bare `str` rejected unless it is behind a reference.

After validation, the const is evaluated. If evaluation succeeds, the value is rendered for the const's crate display target, and the assist replaces the path expression text range with that rendered literal.

## Dependencies
This file depends on HIR const evaluation and type inspection plus syntax path-expression lookup. It uses the assist framework's simple text replacement path rather than a full `SyntaxEditor`.

## Integration Points
The assist is registered as `AssistId::refactor_inline("inline_const_as_literal")`. It fits into the refactor-inline family while staying scoped to a single file edit at the selected const use.

## Risks
Supported type validation is intentionally narrow. Structs, enums, closures, function pointers, and many alias-mediated builtins are rejected. The comments note missing support for type aliases to builtin scalar types. The recursive validator uses a fixed fuel limit and special handling for repeated references, so unusual deep types may be rejected or depend on the fuel heuristic.

## Test/Build Signals
Tests cover all integer widths, booleans, `&str`, chars, block const expressions, tuples, arrays, references, and negative cases for slices from const functions, structs, enums, closures, function pointers, and selecting the const definition rather than a use.
