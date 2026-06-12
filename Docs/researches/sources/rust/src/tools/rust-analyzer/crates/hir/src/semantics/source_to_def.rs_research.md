# Research: sources/rust/src/tools/rust-analyzer/crates/hir/src/semantics/source_to_def.rs

## Purpose

`source_to_def.rs` maps syntax nodes to semantic definition ids. Its module comment describes it as a core IDE mechanism: IDE features start with a cursor position and syntax node, then need the corresponding HIR definition. The algorithm recursively finds the syntactic container, resolves that container to a definition, asks the container for all child definitions, and matches the original child syntax by source pointer.

The file also records the fundamental limitation: one source node can correspond to multiple definitions because of cfgs, tests, path attributes, includes, and macros. Current APIs usually return the first matching answer.

## Important APIs and Data Structures

Key cache:

- `SourceToDefCache<'db>` stores:
  - `dynmap_cache: FxHashMap<(ChildContainer, HirFileId), DynMap>`
  - `expansion_info_cache: FxHashMap<MacroCallId, ExpansionInfo<'db>>`
  - `file_to_def_cache: FxHashMap<FileId, SmallVec<[ModuleId; 1]>>`
  - `included_file_cache: FxHashMap<EditionedFileId, Option<MacroCallId>>`
  - `root_to_file_cache: FxHashMap<SyntaxNode, HirFileId>`

Key context:

- `SourceToDefCtx<'db, 'cache>` holds `db` and mutable cache access while performing lookups.

Key container:

- `ChildContainer` identifies the parent whose children can be searched:
  - `DefWithBodyId`
  - `ModuleId`
  - `TraitId`
  - `ImplId`
  - `EnumId`
  - `VariantId`
  - `GenericDefId`

Important conversion methods:

- File/module: `file_to_def`, `module_to_def`, `source_file_to_def`.
- Items: `trait_to_def`, `impl_to_def`, `fn_to_def`, `struct_to_def`, `enum_to_def`, `union_to_def`, `static_to_def`, `const_to_def`, `type_alias_to_def`, extern/use helpers.
- Fields and variants: `record_field_to_def`, `tuple_field_to_def`, `enum_variant_to_def`.
- Bodies and locals: `block_to_def`, `bind_pat_to_def`, `self_param_to_def`, `label_to_def`, `label_ref_to_def`, `asm_operand_to_def`.
- Macros: `item_to_macro_call`, `macro_call_to_macro_call`, `macro_to_def`, `proc_macro_to_def`, `attr_to_derive_macro_call`, `derive_macro_calls`, `file_of_adt_has_derives`.
- Generics: `type_param_to_def`, `lifetime_param_to_def`, `const_param_to_def`, `generic_param_to_def`.

## Control Flow

Cache setup:

1. `SourceToDefCache::cache` maps a root syntax node to a `HirFileId`; callers in `semantics.rs` populate this after parsing or expansion.
2. `get_or_insert_expansion` obtains `ExpansionInfo`, caches the expanded root, and reuses expansion data.
3. `get_or_insert_include_for` scans relevant crates for include macro invocations and caches included-file-to-macro-call mappings.

File-to-module resolution:

1. `file_to_def` iterates `relevant_crates`.
2. It asks each crate def map for modules corresponding to a file.
3. If none are found, it checks include macro invocations whose included file matches and maps back to modules for the including macro's original file.
4. Results are cached as a small vector of module ids.

General syntax-to-def resolution:

1. A typed method such as `fn_to_def` calls generic `to_def(src, key)`.
2. `to_def` calls `dyn_map(src)`.
3. `dyn_map` calls `find_container` on the syntax node.
4. `find_container` walks parent ancestors, including climbing from macro expansion roots back to macro arguments.
5. `container_to_def` classifies the parent syntax into a `ChildContainer`, distinguishing signature/generic contexts from body contexts.
6. `cache_for` retrieves or computes the child map for `(container, file_id)` by calling `ChildContainer::child_by_source`.
7. The original AST pointer is used to fetch the id from the appropriate `DynMap` key.

Macro-aware ancestor traversal:

- `parent_ancestors_with_macros` repeatedly walks ordinary syntax parents; when it reaches a macro-file root, it uses cached `ExpansionInfo::arg` to climb back to the macro argument's parent.
- It tracks the deepest child in the same file so `container_to_def` can decide whether a child lies in an item body, signature, field list, enum discriminant body, or function parameter pattern.

Container classification examples:

- Function body or parameter patterns become `DefWithBodyId`; function signatures become `GenericDefId`.
- Struct/union field lists become `VariantId`; their generic/signature portions become `GenericDefId`.
- Enum variant discriminant expressions become `DefWithBodyId`; variant field lists become `VariantId`.
- Traits, impls, and enums can be direct containers or generic-def containers depending on what is being resolved.

## Dependencies

Direct dependencies include:

- `base_db::relevant_crates` for crate selection.
- `hir_def` for all core definition ids, lookup, dyn map keys, body/source maps, crate and block def maps, expression store data, labels, and macro ids.
- `hir_expand` for `HirFileId`, `MacroCallId`, `ExpansionInfo`, attribute ids, and macro-file handling.
- `syntax` for AST node classes, names, attributes, and `AstPtr`.
- `tt::TextRange` for AST attribute range matching.
- `child_by_source.rs` for producing child maps.
- `SemanticsImpl` is passed into `bind_pat_to_def` to select the correct inference body for locals.

## Integration Points

This file is consumed primarily by `semantics.rs`:

- `SemanticsImpl::with_ctx` constructs a `SourceToDefCtx`.
- `ToDef` implementations call these methods to map AST nodes to public HIR wrapper types.
- `SemanticsImpl::analyze_impl` calls `find_container` to select the right `SourceAnalyzer` constructor.
- Macro descent uses `get_or_insert_expansion`, derive macro lookup, attr macro lookup, and include macro lookup.
- `store_owner_for`, unsafe analysis, local resolution, and label resolution depend on the container classification here.

It also integrates with `child_by_source.rs` through `ChildContainer::child_by_source`, turning high-level parent ids into concrete `DynMap`s.

## Risks

- The module is intentionally imprecise when multiple crates/configurations map to the same file; `file_to_def` and `source_file_to_def` choose the first result.
- Detached files are noted but not handled in `file_to_def`.
- Include macro handling relies on `relevant_crates` and include invocation caches; stale or incomplete crate relevance can hide included-file definitions.
- Generic parameter containers are found by walking to specific item kinds; unsupported syntactic contexts can fail to resolve generic params.
- `container_to_def` uses text range checks to decide body vs signature/field-list contexts. Off-by-one and macro range issues can select the wrong `ChildContainer`.
- Attribute and derive macro support depends on source maps and AST pointer identity after expansion; macro-generated source can be ambiguous.
- `file_of_adt_has_derives` is deliberately coarse and has a FIXME suggesting it should be per ADT rather than file-level.
- `ChildContainer::GenericDefId` can overlap semantically with other containers such as `EnumId`, but its child domain is generic params rather than enum variants; callers must choose the correct container.

## Test and Build Signals

There are no inline tests in this file. Build signals include:

- `impl_from!` conversions into `ChildContainer`.
- Typed `DynMap` keys ensuring AST pointer/id pairs match.
- Compile-time coverage for every AST-to-def conversion used by `ToDef`.

Runtime/debug signals include:

- `tracing::info_span!` around `file_to_def`, item conversion, `find_container`, and `ChildContainer::child_by_source`.
- Failures generally surface as `None` from `to_def`, missing macro expansion ids, missing labels/locals, or inability to build a `SourceAnalyzer`.

Navigation, macro, derive, include, and completion tests elsewhere are the likely practical test coverage.
