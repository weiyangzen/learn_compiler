# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/utils/gen_trait_fn_body.rs

## Purpose
This module generates non-placeholder bodies for selected trait methods when assists create manual trait implementations. It covers common derivable traits where a syntactic body can be produced from an ADT definition.

## Important APIs/data structures
- `gen_trait_fn_body` is the exported dispatcher. It accepts a `SyntaxFactory`, target function AST, trait path, ADT AST, and optional `hir::TraitRef`.
- Trait-specific generators include `gen_clone_impl`, `gen_debug_impl`, `gen_default_impl`, `gen_hash_impl`, `gen_partial_eq`, and `gen_partial_ord`.
- `make_discriminant` builds `core::mem::discriminant` paths for enum equality/hash cases.
- The implementation relies on `ast::Adt`, `ast::FieldList`, `ast::Variant`, `SyntaxFactory`, and HIR `TraitRef`.

## Control flow
`gen_trait_fn_body` first requires the function to already have a body slot, then dispatches by the final segment of the trait path. Each generator builds an AST `BlockExpr` for structs or enums:
- `Clone` clones each field, matches enum variants, and refuses unions.
- `Debug` builds `f.debug_struct`, `f.debug_tuple`, or `write!` calls depending on ADT shape.
- `Default` fills struct fields with `Default::default()` and skips unions/enums.
- `Hash` hashes struct fields or enum discriminants and skips empty fieldless structs.
- `PartialEq` chains field comparisons, handles enum variants with match arms and fallback discriminant/false checks, and rejects non-self RHS trait refs.
- `PartialOrd` lexicographically compares struct fields with early return on non-equal ordering, skips enums/unions, and rejects non-self RHS trait refs.

## Dependencies
The module depends on `hir::TraitRef` to validate `PartialEq`/`PartialOrd` RHS type arguments and on `syntax::ast`/`SyntaxFactory` to construct fully formed AST expressions, statements, patterns, match arms, calls, and blocks. It is reexported by `utils.rs`.

## Integration points
`add_trait_assoc_items_to_impl` in `utils.rs` exposes this generator to assists that add missing trait members. The output can replace a default `todo!()` body when rust-analyzer can synthesize a more useful implementation for selected standard traits.

## Risks
Generation is intentionally conservative and returns `None` for unsupported ADT or trait shapes, falling back to the caller's placeholder behavior. Enum `PartialOrd` is skipped because `Discriminant` ordering is not stable. The `PartialOrd` fieldless struct path returns `true`, which is suspicious for a `partial_cmp` method that normally returns `Option<Ordering>`; downstream tests should cover whether this path is reachable or accepted. Generated bodies rely on field names and tuple indices staying syntactically valid after AST construction.

## Test/build signals
No inline tests live in this file. Build confidence comes from compiling generated AST code and from assist tests for generated trait impl bodies. Useful targeted checks would cover each supported trait for record structs, tuple structs, unit structs, enums with record/tuple/unit variants, and the unsupported union/custom-RHS cases.
