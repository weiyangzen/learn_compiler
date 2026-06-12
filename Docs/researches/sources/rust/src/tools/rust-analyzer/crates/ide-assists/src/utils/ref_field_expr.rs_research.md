# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/utils/ref_field_expr.rs

## Purpose
This helper decides how to rewrite a field access expression into a path expression during destructuring assists. It determines the expression node to replace and whether the new expression needs dereferencing or parentheses.

## Important APIs/data structures
- `determine_ref_and_parens` returns `(ast::Expr, RefData)` for a given `ast::FieldExpr`.
- `RefData` stores `needs_deref` and `needs_parentheses`.
- `RefData::wrap_expr` and `wrap_expr_with_factory` apply the computed `*` prefix and parentheses using a `SyntaxFactory`.

## Control flow
The algorithm starts pessimistically with both deref and parentheses enabled and targets the field expression itself. It then examines the parent expression:
- Existing parentheses suppress new parentheses and may allow replacing an outer reference.
- An outer `&` cancels the generated deref and can also remove surrounding parens.
- Method calls check semantic auto-ref behavior; if the method receiver is auto-borrowed from an owned value, deref/parens are suppressed.
- Chained field/index access also suppresses deref/parens.
- Try expressions keep deref and parentheses because `?` binds tighter than the intended rewrite.
- Lower-precedence parent contexts do not need parentheses.

## Dependencies
The module uses `syntax` AST node types and tokens plus `AssistContext` semantic APIs. Method-call handling resolves the method and inspects its self parameter access through HIR.

## Integration points
Destructuring and field-refactoring assists can use this before replacing expressions like `t.0` with destructured bindings, preserving semantics around `&`, method receivers, nested accesses, indexing, and `?`.

## Risks
The auto-ref check deliberately handles only the value-to-reference case and avoids more complex auto-ref/deref combinations, so some safe rewrites may be missed. The parent-expression heuristic is syntax sensitive and may need updates if Rust expression precedence or new AST forms change. `needs_deref`/`needs_parentheses` are private fields, so behavior is controlled only through wrapper methods.

## Test/build signals
No inline tests are present. Expected coverage should come from assists that destructure tuple/record fields in method-call, ref, paren, index, field-chain, and try-expression contexts.
