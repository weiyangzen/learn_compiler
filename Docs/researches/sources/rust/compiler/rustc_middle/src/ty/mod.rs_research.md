# Research: sources/rust/compiler/rustc_middle/src/ty/mod.rs

## Purpose

`ty/mod.rs` is the root of rustc_middle's internal type representation. It re-exports the type-system submodules, defines shared resolver/type metadata, provides core wrappers such as `Ty`, `Term`, `ParamEnv`, `TypingEnv`, ADT variant and field metadata, and hosts utility methods on `TyCtxt`.

## Important APIs and Data Structures

- Public module surface: re-exports for ADTs, generics, predicates, regions, instances, lists, opaque type keys, patterns, layout-related diagnostics, typeck results, vtables, and diagnostics.
- Resolver data: `ResolverGlobalCtxt`, `PerOwnerResolverData`, `ResolverAstLowering`, `DelegationInfo`, and `MainDefinition`.
- Type wrappers: `Ty<'tcx>` wraps interned `TyKind` with cached type info; `Term<'tcx>` pointer-tags either a `Ty` or `Const`.
- Predicate environments: `Clauses`, `ParamEnv`, `ParamEnvAnd`, `TypingEnv`, and `PseudoCanonicalInput`.
- Opaque hidden types: `ProvisionalHiddenType`, `DefinitionSiteHiddenType`, and `DefiningScopeKind`.
- ADT metadata: `VariantFlags`, `VariantDef`, `VariantDiscr`, `FieldDef`, `Destructor`, and `AsyncDestructor`.
- Compiler utilities: `ImplOverlapKind`, `ImplTraitInTraitData`, `CrateInherentImpls`, `SymbolName`, `DestructuredAdtConst`, `fnc_typetrees`, and `typetree_from_ty`.

## Control Flow

The module first establishes the public `ty` namespace by importing and re-exporting submodules. Local methods then layer behavior onto shared structures. Visibility comparisons walk the `DefId` parent chain through `def_id_partial_cmp` and expose `is_accessible_from`, `partial_cmp`, and `greater_than`. `Term` packs a type or const by stealing low pointer tag bits, then unpacks by masking the pointer and reconstructing the appropriate interned wrapper.

`TypingEnv` constructors create fully monomorphized, non-body analysis, or post-analysis environments; `with_post_analysis_normalized` reveals opaque types in bounds when needed and switches to `PostAnalysis`. Opaque hidden-type remapping builds a reverse generic-argument map, optionally erases regions during HIR typeck, and delegates to `opaque_types::ReverseMapper`. `TyCtxt` methods provide name/attribute lookup, associated item helpers, impl-overlap checks, variant lookup, MIR body lookup for instances, coroutine layout selection, constness classification, and function ABI dispatch. The TypeTree helpers recursively summarize scalar, pointer, array, slice, tuple, and struct layouts with depth and cycle limits.

## Dependencies

This file depends on nearly every local `ty` submodule plus HIR definitions, spans, attributes, target ABI types, query providers, MIR bodies and coroutine layouts, rustc_type_ir traits, stable hashing, serialization, arenas, diagnostics, and metadata structures.

## Integration Points

`ty/mod.rs` is the integration point for the rest of `rustc_middle::ty`. `provide` registers providers from closure, context, erase-regions, inhabitedness, util, print, bug, trait-def, and vtable modules. Re-exported types are consumed by type checking, trait solving, MIR, codegen, metadata, diagnostics, privacy, layout, and const evaluation. The `HasAttrs` impls let `find_attr!` work uniformly with `DefId`, `LocalDefId`, `OwnerId`, and `HirId`.

## Risks

Because this module is central, small representation changes have wide impact. `Term` pointer tagging assumes alignment leaves low bits free. `Visibility` ordering assumes same-crate `DefId` indices reflect parent-before-child allocation. `TypingEnv` must not be used with values containing inference-context-local data in pseudo-canonical queries. `VariantDef` and `FieldDef` equality/hash rely on uniqueness by `DefId`. Coroutine and async-drop layout code must avoid cycles and handle unavailable MIR layouts without ICEs.

## Test and Build Signals

Signals include full compiler builds catching re-export and exhaustiveness regressions, metadata encode/decode tests for type structures, trait and visibility tests, opaque type mismatch diagnostics, coroutine layout tests, instance MIR lookup tests, and ABI tests. The TypeTree helpers should be checked with scalar, pointer, tuple, array, slice, and struct autodiff cases, including recursive or deeply nested types that exercise the depth limit.
