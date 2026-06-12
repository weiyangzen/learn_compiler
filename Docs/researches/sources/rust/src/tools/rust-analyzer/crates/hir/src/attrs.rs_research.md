# Research: sources/rust/src/tools/rust-analyzer/crates/hir/src/attrs.rs

## Purpose

This file provides the high-level HIR attribute and documentation interface. It maps public code-model objects such as modules, functions, ADTs, fields, generic parameters, impls, and macros onto lower-level `hir_def` attribute owners, then exposes common attribute queries through `AttrsWithOwner` and `HasAttrs`.

It also implements doc-link path resolution for documentation comments. Given a documented definition and a link string, it resolves the link in the correct namespace and source scope, including associated items and fields when the direct module path lookup fails.

## Important APIs/Data Structures

- `AttrsOwner` identifies the underlying attribute source: `AttrDefId`, `FieldId`, `LifetimeParamId`, `TypeOrConstParamId`, or `Dummy`.
- `AttrsWithOwner` stores precomputed `AttrFlags` plus the owner needed for richer queries such as unstable feature names, lang items, cfgs, doc aliases, and docs.
- `HasAttrs` is implemented for HIR code-model types and provides `attrs`, `attr_id`, and `hir_docs`.
- `resolve_doc_path_on` is the public doc-link resolver for any `HasAttrs` definition.
- `resolve_doc_path_on_`, `resolve_assoc_or_field`, `resolve_assoc_item`, `resolve_impl_trait_item`, `resolve_field`, and `as_module_def_if_namespace_matches` implement the resolution pipeline.
- `doc_modpath_from_str` converts rustdoc-style link strings into `ModPath`.

The file uses namespace-sensitive return values through `DocLinkDef`, `ModuleDef`, `Field`, and `Namespace`.

## Control Flow

Attribute access starts with `HasAttrs::attrs`. The method calls `attr_id` on the code-model object, then dispatches to one of the `AttrsWithOwner::new*` constructors. Each constructor queries `AttrFlags` for the specific owner kind. Convenience methods on `AttrsWithOwner` then either inspect bits in `AttrFlags` or call owner-sensitive helpers on `AttrFlags`.

`impl_has_attrs!` and `impl_has_attrs_enum!` reduce boilerplate for common wrapper types. Special cases include builtin derive functions and builtin derive impls, which use `Dummy`, and generic parameters, which distinguish type/const parameters from lifetime parameters.

Doc-link resolution begins by selecting a resolver from the attribute owner. Inner module docs resolve in the module itself, while outer module docs resolve from the parent module if present. The link string is parsed into a `ModPath` and resolved in item namespaces. If direct resolution succeeds, the requested namespace filters the result. If direct resolution fails, the last segment is interpreted as an associated item or field name relative to the resolved base path.

Associated or field resolution first resolves the base path in type namespace. It handles trait `Self`, generic params that are trait self types, ADTs, enum variants, non-associated type aliases, builtin types, and traits. It tries inherent associated items first, then trait-provided items through method resolution, then fields or enum variants.

## Dependencies

The file depends on `hir_def` for attribute owner IDs, attribute flags/docs, generic parameters, item containers, paths, namespaces, resolvers, and trait items. It uses `hir_expand` names and module paths, `hir_ty` for the HIR database, method resolution, typing mode, and inference context, and `intern::Symbol` for interned attribute strings.

Within the `hir` crate, it depends on most public code-model wrappers: ADTs, fields, functions, impls, traits, modules, constants, macros, generic params, `DocLinkDef`, `LangItem`, `Type`, and namespace-facing definitions.

## Integration Points

This module is a major bridge from public HIR wrappers to lower-level `hir_def::attrs::AttrFlags`. It powers public APIs such as `attrs`, `hir_docs`, `doc_aliases`, `cfgs`, `lang`, and unstable/deprecated/doc-hidden checks.

Doc-link resolution integrates with name resolution (`Resolver`), type APIs (`Type::iterate_assoc_items`, `Type::as_adt`), method resolution (`MethodResolutionContext::probe_for_name`), trait item data, and field lookup. It also constructs a `DbInterner` and inference context to resolve trait items reachable through method lookup.

## Risks

`doc_modpath_from_str` is marked with a FIXME saying it is not the right way to obtain a module path. It uses simple string splitting, strips generic suffixes after `<`, and recognizes tuple field indices, so malformed or more complex rustdoc links may not be represented precisely.

Several owner kinds return no docs, no cfgs, or no unstable feature details even when flags indicate instability. The comment on `unstable_feature` warns that fields and similar owners can be unstable without exposing the feature symbol.

Trait and associated item resolution contains deliberate limitations. Generic parameters with trait bounds do not resolve `name` to trait items. Associated type aliases are not normalized, so member resolution through them returns `None`. Method resolution accepts private matches for doc links, which is useful for documentation but can differ from ordinary access checking.

## Test/Build Signals

This file has no inline tests. Build signals come from exhaustive matching over `AttrDefId`, `AttrsOwner`, `TypeNs`, `AssocItemId`, and code-model enums. Runtime validation is likely covered by higher-level documentation, hover, navigation, and attribute tests elsewhere in the crate.

Tracing is not used here, so failures are mainly visible through unresolved doc links, missing docs/attrs in UI features, namespace mismatches, or compile errors when lower-level ID enums change.
