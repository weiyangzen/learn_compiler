# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/resolver.rs

## Purpose

This file provides the high-level name-resolution facade used outside raw def-map collection. `Resolver` combines module item scopes, block scopes, generic parameter scopes, expression local scopes, labels, macro hygiene ribs, and preludes to answer type, value, macro, lifetime, visibility, and completion-scope queries.

## Important APIs and data structures

- `Resolver<'db>` stores an inner-to-outer scope stack plus a base `ModuleItemMap`.
- `Scope` variants represent block item maps, generic params, expression scopes, and macro definition scopes.
- `TypeNs`, `ValueNs`, `ResolveValueResult`, `LifetimeNs`, and `ScopeDef` encode resolved results for different namespaces.
- Main methods include `resolve_path_in_type_ns`, `resolve_path_in_value_ns`, `resolve_path_as_macro`, `resolve_lifetime`, `resolve_visibility`, `names_in_scope`, `traits_in_scope`, and conflict checks for rename operations.
- `HasResolver` builds resolvers for modules, items, impls, traits, bodies, variants, macros, and containers.

## Control flow

Resolution generally walks `self.scopes()` from innermost to outermost, then falls back to the base module scope. Type resolution checks explicit path kinds first, then `Self` and generic type params, then module paths. Value resolution distinguishes single-segment paths, where locals and const params can shadow items, from multi-segment paths, where a prefix can resolve as a type for associated-item handling. Macro definition scopes can adjust hygiene context so macro-expanded local references resolve correctly.

`resolver_for_scope` and `update_to_inner_scope` extend an item resolver with expression scopes and block def maps for a given expression position. `HasResolver` implementations compose container resolvers with generic parameter scopes as needed.

## Dependencies

This file depends on base-db crates, `hir_expand` paths/macros/names, expression stores and scopes, generic parameter data, item scopes, nameres def maps, `PerNs`, signature queries, source mapping, lifetime refs, and visibility.

## Integration points

`Resolver` is consumed by type inference, diagnostics, assists/refactors, completion, visibility lowering, trait collection, and macro lookup. It is the bridge from syntactic/contextual HIR IDs to semantic name-resolution results.

## Risks

Partial resolution is intentional for associated-item-like paths, so callers must use the `*_fully` helpers when partial prefixes are unacceptable. Macro hygiene handling is delicate because a macro can refer to variables before its declaration. Block scopes can create multiple nested def maps; comments note possible O(n²) behavior. Builtin fallback and module shadowing rules must stay aligned with `path_resolution.rs`.

## Test/build signals

The listed nameres tests exercise module and item resolution indirectly. Resolver-specific signals also come from hir-ty inference, completion, rename, and visibility tests elsewhere in rust-analyzer. Within this subset, macro hygiene, block def-map, enum variant, builtin primitive, and trait-in-scope behavior are the most relevant signals.
