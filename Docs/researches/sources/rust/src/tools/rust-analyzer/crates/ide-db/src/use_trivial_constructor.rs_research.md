# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/use_trivial_constructor.rs

## Purpose
This module generates an expression for a type's trivial constructor when the type can be constructed without fields.

## Important APIs/Data Structures
`use_trivial_constructor` and `use_trivial_constructor_with_factory` both accept a database, an AST path, a `hir::Type`, and an edition. They return an `ast::Expr` for a unit struct or a single-unit-variant enum.

## Control Flow
The functions inspect `ty.as_adt()`. For enums, they require exactly one variant and require that variant to be `StructKind::Unit`, then append the variant segment to the provided path. For unit structs, they return the path expression directly. Other types return `None`.

## Dependencies
The code uses HIR ADT and struct-kind APIs, `span::Edition`, `syntax::ast::make`, `SyntaxFactory`, and `ToSmolStr` for edition-aware names.

## Integration Points
`missing_fields.rs` uses this helper when generating default field expressions, allowing fields of unit-like types to be filled with their constructor instead of `todo!()` or `_`.

## Risks
Enums with multiple unit variants are intentionally not handled because no single obvious constructor exists. Paths are supplied by callers, so correctness depends on prior path resolution and import decisions.

## Test/Build Signals
There are no local tests. Behavior is covered indirectly by missing-field fix tests that choose default constructors for unit structs or single-variant unit enums.
