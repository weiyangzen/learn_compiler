# Research: sources/rust/src/tools/rust-analyzer/crates/hir/src/semantics/child_by_source.rs

## Purpose

`child_by_source.rs` builds inverse lookup maps from child syntax nodes to child HIR ids. During HIR construction, parent syntax is lowered into child definitions. This file supports the reverse IDE operation: given a child AST node and a known parent/container definition, find the corresponding semantic id.

It is used by `source_to_def.rs` through `ChildContainer::child_by_source`, which asks a container to populate a `DynMap` keyed by AST pointer type.

## Important APIs and Data Structures

The central trait is:

- `ChildBySource`, with `child_by_source` and `child_by_source_to`. Implementors populate a `DynMap` with `hir_def::dyn_map::keys` entries.

Implemented containers:

- `TraitId`
- `ImplId`
- `ModuleId`
- `ItemScope`
- `VariantId`
- `EnumId`
- `DefWithBodyId`
- `GenericDefId`

Important helper functions:

- `insert_item_loc` inserts an item id into a `DynMap` if the item's AST location belongs to the requested `HirFileId`.
- `add_assoc_item` dispatches associated function/const/type alias ids into the appropriate map key.

Important map entries:

- Item keys such as `FUNCTION`, `CONST`, `TYPE_ALIAS`, `STATIC`, `TRAIT`, `STRUCT`, `UNION`, `ENUM`, `IMPL`, `EXTERN_BLOCK`, `EXTERN_CRATE`, and `USE`.
- Field keys `RECORD_FIELD` and `TUPLE_FIELD`.
- Generic keys `TYPE_PARAM`, `CONST_PARAM`, and `LIFETIME_PARAM`.
- Macro keys `MACRO_CALL`, `ATTR_MACRO_CALL`, `DERIVE_MACRO_CALL`, `MACRO_RULES`, `MACRO2`, and `PROC_MACRO`.
- Body/block key `BLOCK`.
- Enum key `ENUM_VARIANT`.

## Control Flow

For trait and impl containers:

1. Read lowered trait/impl item data.
2. Insert macro calls whose AST ids match `file_id`.
3. Insert associated items via `add_assoc_item`.
4. Read signature source maps and insert macro expansions from signature lowering.

For module containers:

1. `ModuleId` delegates to the module's `ItemScope`.
2. `ItemScope` inserts declarations, impls, extern blocks, extern crates, uses, unnamed consts, attribute macro invocations, legacy macros, derive macro invocations, and function-like macro invocations.
3. Module definitions are dispatched by `add_module_def`, which handles ordinary items and macro definitions but ignores nested modules, enum variants, and builtin types as direct declarations in this mapping path.

For variant and enum containers:

1. `VariantId` reads field child sources and maps tuple or record field AST pointers to `FieldId`s.
2. It also inserts field-source macro expansions.
3. `EnumId` maps AST variants to `EnumVariantId`s and inserts enum signature macro expansions.

For definitions with bodies:

1. `DefWithBodyId` reads body and source map.
2. If the body owner is an enum variant, it also populates variant fields.
3. It inserts macro expansions from the body source map.
4. It walks block modules inside the body, merges their item scopes into the same map, and inserts `BLOCK` ids.

For generic definitions:

1. Determine the file id and generic param list for the definition.
2. Return early if the requested file differs.
3. Read `GenericParams` with source map.
4. Insert type/const params and lifetime params, skipping the implicit `Self` type param for traits.
5. Insert macro expansions from generic param lowering.

## Dependencies

Direct dependencies include:

- `hir_def` ids, lookup traits, AST location traits, item scopes, signatures, generic params, bodies, and dynamic map keys.
- `hir_expand::HirFileId` for file filtering.
- `span::AstIdNode` and `syntax::{ast, AstPtr}` for stable syntax pointers.
- `either::Either` for tuple-vs-record field source variants.

This file depends on the lowering/source-map APIs of `hir_def`, but does not perform name or type resolution itself.

## Integration Points

The main integration point is `SourceToDefCtx::cache_for` in `source_to_def.rs`, which memoizes `(ChildContainer, HirFileId) -> DynMap` by calling this trait.

Consumers indirectly include:

- `SemanticsImpl::to_def` and all `ToDef` implementations.
- Macro call, derive call, attr macro, and generic parameter resolution from syntax.
- Container lookup for source analyzer construction.
- Field, enum variant, block, and local container mapping for IDE navigation.

## Risks

- Correctness depends on exact `HirFileId` filtering. A missed filter can map syntax from the wrong expansion/file; an overly strict filter can hide valid generated syntax.
- `ItemScope` derive macro insertion contains a FIXME questioning whether the selected crate is correct.
- Generic parameter mapping relies on zipped lowered params and AST params; mismatches in lowering order would break source-to-def mapping.
- Trait `Self` is skipped manually with `unwrap`; the code assumes trait generic params always contain that implicit slot.
- `DefWithBodyId` merges all block-expression inner item scopes into one map for the containing definition. This is intentional but can obscure block locality if consumers assume a narrower scope.
- Nested `ModuleDefId::ModuleId`, enum variants, and builtin types are ignored in `add_module_def`; module declarations are handled through other paths, so changes must preserve that split.

## Test and Build Signals

There are no inline tests in this file. Build signals are mostly type-level: every insertion must match the `DynMap` key's AST pointer and id types.

Useful runtime/debug signals are indirect:

- Source-to-def failures in callers will show up as missing `to_def` results.
- Macro and derive navigation tests elsewhere would exercise `MACRO_CALL`, `ATTR_MACRO_CALL`, and `DERIVE_MACRO_CALL` map entries.
- Field, generic parameter, enum variant, and block navigation tests would exercise the container-specific implementations.
