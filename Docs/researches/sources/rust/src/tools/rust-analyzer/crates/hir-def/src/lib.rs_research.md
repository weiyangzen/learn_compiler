# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/lib.rs

## Purpose
`lib.rs` is the public root of the `hir-def` crate. It declares crate modules, re-exports key crates and traits, defines the central ID and location types for Rust definitions, and provides cross-cutting utilities for module ownership, macro calls, generic/body ownership, attributes, variants, completions, and macro expansion.

## Important APIs and Data Structures
Module declarations expose `db`, `attrs`, `builtin_type`, `item_scope`, `per_ns`, `signatures`, `dyn_map`, `item_tree`, `builtin_derive`, `lang_item`, `unstable_features`, `hir`, `expr_store`, `resolver`, `nameres`, `src`, `find_path`, `import_map`, and `visibility`.

`ItemLoc<N>` and `AssocItemLoc<N>` store AST IDs plus module or associated-item containers. `impl_intern!` and `impl_loc!` reduce interned ID boilerplate. ID families include `FunctionId`, `StructId`, `UnionId`, `EnumId`, `ConstId`, `StaticId`, `TraitId`, `TypeAliasId`, `ImplId`, `UseId`, `ExternCrateId`, `ExternBlockId`, `EnumVariantId`, macro IDs, `BlockId`, `ModuleId`, fields, params, containers, ADTs, variants, bodies, generics, callables, and attribute targets.

Important enums include `ItemContainerId`, `AdtId`, `MacroId`, `ModuleDefId`, `DefWithBodyId`, `AssocItemId`, `GenericDefId`, `ExpressionStoreOwnerId`, `CallableDefId`, `AttrDefId`, and `VariantId`. `HasModule` standardizes module/crate lookup across IDs.

`macro_call_as_call_id` resolves a macro path, handles eager builtin macro input expansion, creates fn-like macro call IDs, and reports `UnresolvedMacro`. `Complete` encodes rust-analyzer completion opt-out attributes.

## Control Flow
Most definition IDs are interned through salsa lookup keys, then linked back to source through `Lookup` and `src::HasSource`. Helper impls let downstream code convert between granular IDs and supertypes, find a definition's module, get fields or enum variants, query impl/trait items, and identify generic owners.

`ModuleId` resolves to either a crate-level def map or block def map depending on its `block` field. `ExpressionStoreOwnerId` and `GenericDefId` route body/signature/field queries to the proper generic context. Macro call construction first resolves the macro definition, special-cases eager builtins, then interns a `MacroCallKind::FnLike` call when appropriate.

## Dependencies
The root depends on `base_db`, `hir_expand`, `span`, `syntax`, `salsa`, `intern`, `rustc_abi`, and many local modules. It re-exports `hir_expand::{Intern, Lookup, tt}` and type aliases such as `FxIndexMap`.

## Integration Points
Every `hir-def` submodule uses these IDs and supertypes as shared currency. `item_scope.rs` stores `ModuleDefId`, `MacroId`, and item IDs. `item_tree` creates source AST IDs that later become interned IDs. `lang_item.rs`, `resolver`, `nameres`, `expr_store`, signatures, and downstream crates rely on `HasModule`, `Lookup`, and conversions defined here.

## Risks
Because this file defines central type topology, small changes can have crate-wide impact. Interned location containers must remain consistent with `HasModule` and `AstIdLoc` impls. The lifetime-erased `ModuleId` conversion is unsafe and depends on query-bound use. Macro call resolution must respect eager macro expansion and macro style, or expansion can recurse incorrectly or resolve non-fn-like macros as calls. Adding a new definition kind requires updating conversion, module lookup, attribute, generic, and body-owner enums as appropriate.

## Test/Build Signals
The whole `hir-def` crate is the test surface for this file. Macro expansion tests cover `macro_call_as_call_id` behavior. Name resolution, item-tree, signature, expression-store, and lang-item tests cover ID conversions and module ownership indirectly.
