# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/unwrap_tuple.rs

## Purpose

This handler implements the `unwrap_tuple` assist. It turns a tuple destructuring `let` binding into multiple individual `let` bindings, and it also supports `let` expressions by converting tuple matching into chained `let` conditions with `&&`.

## Important APIs/Data Structures

- `unwrap_tuple(acc, ctx)` is the assist entry point.
- `Either<ast::LetStmt, ast::LetExpr>` allows the same logic to handle statement bindings and condition-position `let` expressions.
- `AstNodeEdit::indent_level()` is used to preserve local indentation when generating multiple declarations.
- `ast::Pat::TuplePat`, `ast::Type::TupleType`, and `ast::Expr::TupleExpr` are the required syntactic inputs.
- `itertools::izip!` walks tuple patterns, optional tuple type fields, and initializer fields together.

## Control Flow

The handler starts from the `let` token at the cursor and casts the token parent to either a `LetStmt` or `LetExpr`. For statements, it requires an initializer and emits plain `let ... = ...;` lines. For `let` expressions, it increases indentation, requires the expression operand, and emits `&& let ... = ...` fragments without semicolons.

Applicability is intentionally narrow: the pattern must be a tuple pattern, the initializer must be a tuple expression, and if an explicit type is present it must be a tuple type. Pattern and initializer arities must match, and explicit tuple type arity must also match when present. The edit then builds a string containing one declaration per field, carrying per-field type ascriptions when the original binding had a tuple type. The replacement range is the original `let` parent, and a leading `&& ` prefix is stripped when replacing a top-level `let` expression so the first condition remains syntactically valid.

## Dependencies

The implementation depends on `syntax` AST nodes and token lookup for `T![let]`, `either` for dual `LetStmt`/`LetExpr` handling, and `itertools` for synchronized tuple-field traversal. It uses the assist accumulator and text replacement APIs from the local assist infrastructure.

## Integration Points

`lib.rs` registers this handler in the global assist list as `unwrap_tuple::unwrap_tuple`. The file contains its own unit tests under `#[cfg(test)]`, using `crate::tests::check_assist`. The doc comment example is mirrored by a generated doctest in `tests/generated.rs`.

## Risks

The edit is string-based rather than syntax-factory-based, so formatting depends on `Display` output for AST fragments and on the computed indentation string. The assist does not attempt semantic validation: it only supports literal tuple expressions, not values of tuple type or function calls returning tuples. It also does not handle rest patterns, nested tuple expansion beyond preserving the nested pattern text, tuple arity mismatches, or non-tuple type ascriptions. The `let` expression branch is sensitive to Rust syntax for chained `let` conditions and could need updates if parser formatting expectations change.

## Test/Build Signals

Local tests cover two- and three-element tuple statements, `let` expressions in `if`, and tuple type ascriptions. The generated doctest covers the basic statement case. Useful validation commands are `cargo test -p ide-assists unwrap_tuple` or the full `ide-assists` test suite. Additional high-value tests would cover indentation inside nested blocks, mismatched arity not-applicable cases, nested tuple patterns, and tuple fields with comments or multi-line expressions.
