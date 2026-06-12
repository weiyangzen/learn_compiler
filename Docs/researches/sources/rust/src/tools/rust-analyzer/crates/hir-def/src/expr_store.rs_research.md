# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/expr_store.rs

## Purpose

This file defines `ExpressionStore`, the shared lowered storage for expressions, patterns, bindings, labels, type refs, lifetimes, source maps, macro expansion records, format/asm template captures, and lowering diagnostics. It is the central data container used by function bodies, signatures, variant fields, and downstream HIR/type analysis.

## Important APIs/Data Structures

- `ExpressionStore` stores optional expression-only data plus always-available `Arena<TypeRef>` and `Arena<LifetimeRef>`.
- `ExpressionOnlyStore` contains arenas for `Expr`, `Pat`, `Binding`, and `Label`, binding owners, block scopes, identifier hygiene, and expression roots.
- `ExpressionStoreSourceMap` maps lowered IDs back to syntax and syntax nodes back to lowered IDs, split into expression-only and type/lifetime maps.
- `ExpressionOnlySourceMap` stores expression, pattern, label, binding-definition, field, template, macro expansion, and diagnostics maps.
- `ExpressionStoreBuilder` is the mutable accumulation structure consumed by `finish`.
- `ExpressionStoreDiagnostics` records inactive code, unresolved macro calls, label errors, await misuse, and extern-fn pattern errors.
- `HygieneId` wraps `SyntaxContext` for comparison-focused hygiene tracking with root edition stripped.
- Type aliases such as `ExprSource`, `PatSource`, `LabelSource`, `FieldSource`, `TypeSource`, and `MacroCallPtr` standardize `InFile<AstPtr<_>>` source references.
- `StoreVisitor` and `StoreVisitorExt` define traversal hooks over expressions, patterns, types, lifetimes, paths, generic args, and bounds.

## Control Flow

Lowering code fills `ExpressionStoreBuilder` arenas and maps, then calls `finish`. `finish` shrinks arenas/maps, detects whether expression-only data exists, constructs an `ExpressionOnlyStore` only when expressions, labels, patterns, or bindings are present, and constructs an expression-only source map when expressions, macro expansions, or diagnostics exist. This keeps type-only stores smaller.

`ExpressionStore::of` and `with_source_map` dispatch on `ExpressionStoreOwnerId`: signatures route to the appropriate signature query, bodies route to `Body`, and variant fields route to `VariantFields`. Consumers can iterate expression roots, find the root that owns a specific expression/pattern/binding, walk inner-item block scopes, inspect binding ownership/upvar status, and retrieve hygiene for path-like expressions or patterns.

Traversal APIs use exhaustive matches rather than field wildcards. `visit_expr_children`, `visit_pat_children`, and `visit_type_ref_children` call a visitor for every immediate child ID, including expressions inside patterns when requested. Convenience methods walk child expressions, child expressions excluding pattern contents, expressions inside patterns, all nested patterns, and bindings inside patterns.

Source-map APIs return syntax for lowered IDs or IDs for syntax nodes, expose macro expansions, retrieve record field syntax, map format and asm implicit captures, and surface lowering diagnostics.

## Dependencies

The file depends on arena storage from `la_arena`, `hir` expression/pattern/type data structures, `type_ref` data, `expr_store::path`, `nameres::{block_def_map, DefMap}`, signature and variant-field queries, `DefDatabase`, `syntax::ast` pointers, `hir_expand` file/macro/name/path types, `cfg`, `span`, `rustc_hash`, `smallvec`, and `thin_vec`.

## Integration Points

- `expr_store/body.rs` wraps this store in `Body` for definitions with executable bodies.
- Signature and variant-field modules use the same store for type refs, const refs, and field data.
- Downstream type inference, diagnostics, name resolution, IDE navigation, format-args handling, inline asm handling, and macro expansion tracking consume the store and source map.
- `blocks` connects lowered block expressions back to block `DefMap`s for inner item scopes.
- Re-exported lower helpers (`hir_assoc_type_binding_to_ast`, `hir_generic_arg_to_ast`, `hir_segment_to_ast_segment`) connect HIR paths/generic args back to syntax.

## Risks

- `assert_expr_only` panics if callers index expression, pattern, binding, or label data on a type-only store.
- `find_root_for` depends on sorted `expr_roots` end indexes and uses partitioning; malformed builder roots can map IDs to wrong inference roots.
- The visitor matches must be updated whenever `Expr`, `Pat`, `TypeRef`, path, generic arg, or type-bound variants change; missed variants can break inference or diagnostics.
- Coroutine closure helpers assume coroutine and closure expression IDs are adjacent.
- Source maps intentionally may return `SyntheticSyntax` for desugared or macro-generated nodes; consumers must handle missing syntax.
- `PartialEq` for source maps compares reverse maps and selected volatile data only, so equality assumptions should remain aligned with incremental recomputation needs.

## Test/Build Signals

There are no local tests in this file, but it declares `#[cfg(test)] mod tests` for the broader `expr_store` module. Compile-time exhaustiveness provides strong signals when HIR enums change. Runtime validation is indirect through lowering, body, source-map, type inference, diagnostics, format args, macro expansion, and IDE navigation tests.
