# Research: sources/rust/src/tools/rust-analyzer/crates/hir/src/has_source.rs

## Purpose

This file provides source-location access for high-level HIR objects. It defines the `HasSource` trait and implements it for code-model types that can be mapped back to syntax nodes or source ranges.

It also provides module-specific source APIs because modules can have both a declaration source and a definition source. The implementation supports ordinary source-backed items, macro-related items, closure parameters, labels, inline assembly operands, and builtin derive artifacts that may have a range but no direct AST node of the expected type.

## Important APIs/Data Structures

- `HasSource` defines associated type `Ast: AstNode`, `source(db) -> Option<InFile<Self::Ast>>`, and `source_with_range(db) -> Option<InFile<(TextRange, Option<Self::Ast>)>>`.
- `Module` has dedicated methods: `definition_source`, `definition_source_range`, `definition_source_file_id`, `is_mod_rs`, `as_source_file_id`, `is_inline`, `declaration_source`, and `declaration_source_range`.
- Implementations cover `Field`, `Adt`, `Variant`, `Struct`, `Union`, `Enum`, `EnumVariant`, `Function`, `Const`, `Static`, `Trait`, `TypeAlias`, `Macro`, `Impl`, `TypeOrConstParam`, `LifetimeParam`, `LocalSource`, `Param`, `SelfParam`, `Label`, `ExternCrateDecl`, and `InlineAsmOperand`.
- Special wrapper AST types include `FieldSource`, `LocalSource`, and `Either` combinations for items with multiple possible AST representations.

## Control Flow

The default `source_with_range` calls `source`, extracts the syntax node text range, and pairs it with the AST node. Implementations that can have source ranges without direct AST nodes override it.

Most item implementations call `lookup(db).source(db)` or `loc(db).source(db)` on the underlying ID. Sum types such as `Adt` and `Variant` dispatch to the concrete item and wrap the resulting AST into a shared AST enum.

Fields use `VariantId::child_source` and map positional or named field syntax into `FieldSource`. Generic parameters use the parent `child_source` table and index by local ID.

Functions and impls special-case builtin derive artifacts. `source()` for builtin derive methods may fall back to the trait method source, while `source_with_range()` returns the derive source range with `None` for the AST node. Builtin derive impls similarly return no direct impl node but can expose the derive range.

Parameters either inspect a function parameter list or recover closure parameter syntax through an `ExpressionStore` source map. Labels and inline assembly operands also use expression store source maps to locate syntax.

## Dependencies

The file depends on `hir_def` lookup traits, callable IDs, macro IDs, variant IDs, expression stores, module origins, module source types, and child/source mapping traits. It uses `hir_expand` file wrappers, `hir_ty` interned closure data and `AnyImplId`, `syntax` AST nodes, and token-tree `TextRange`.

Within the `hir` crate, it uses many code-model types including ADTs, functions, impls, modules, params, labels, inline assembly operands, macros, fields, and variants, along with `db::HirDatabase`.

## Integration Points

This file is the bridge from semantic HIR objects back to syntax, which is essential for navigation, go-to definition, rename, diagnostics, hover ranges, and assists. It integrates with `SemanticsImpl::source` indirectly; the trait documentation recommends using semantics-level source lookup when a semantics cache is available.

Module source APIs integrate with definition maps and module origins, exposing whether a module is inline, file-based, crate root, or `mod.rs`. Closure, label, and inline asm support integrates with `ExpressionStore::with_source_map`.

## Risks

The trait returns `Option` even though many current implementations can always return source. The comments explain this is to support rlib or non-source-backed definitions in the future. Callers must handle `None`.

Builtin derive handling is intentionally asymmetric: `source()` may return a trait method AST for a generated method, while `source_with_range()` returns the derive range with no AST node. Callers that assume both APIs identify the same syntax can behave incorrectly.

Several implementations depend on AST shape recovery after source-map lookup. Closure parameter and inline assembly lookup can fail if the recovered syntax is not the expected AST node. `SelfParam::source` depends on the function source containing a self parameter and will return `None` for generated or unusual cases.

## Test/Build Signals

There are no inline tests. Compile-time signals include exhaustive matches over function, impl, macro, ADT, and variant enum wrappers. Runtime validation is expected through navigation and source mapping tests elsewhere.

Important behavioral signals include correct source ranges for modules, builtin derives, generic parameters, fields, closure params, labels, and inline asm operands; graceful `None` results for unsupported generated items; and preservation of `InFile` file IDs when mapping AST nodes.
