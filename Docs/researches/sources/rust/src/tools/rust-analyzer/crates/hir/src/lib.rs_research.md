# Research: sources/rust/src/tools/rust-analyzer/crates/hir/src/lib.rs

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_17859b3541f8_0001: lines 1-7256
- chunk_76a5968fdf96_0002: lines 7257-7470

## Synthesized Findings

### chunk_17859b3541f8_0001 lines 1-7256

# Chunk Research: chunk_17859b3541f8_0001

Source: `sources/rust/src/tools/rust-analyzer/crates/hir/src/lib.rs`
Line range: 1-7256

## Scope Summary

This chunk covers almost the entire `hir` crate facade in rust-analyzer. It defines the high-level, IDE-facing HIR API over lower-level `hir_def`, `hir_expand`, `hir_ty`, `base_db`, and `syntax` internals. The file presents object-style wrapper types such as `Crate`, `Module`, `ModuleDef`, `Function`, `Type`, `Trait`, `Impl`, `Local`, `AssocItem`, and many related entities, then wires them to compiler-style query databases through `HirDatabase` and `DefDatabase`.

The chunk starts with module declarations, public re-exports, and imports, then defines public wrappers and conversion enums for crates, modules, definitions, fields, ADTs, function bodies, generics, impls, closures, types, callables, layout, scope definitions, visibility, crate ownership, containers, and name lookup. It ends at line 7256 inside the `impl_has_name_no_db!` macro definition, before that macro body is closed.

## Public API Surface

Primary facade modules and re-exports:

- Internal modules: `attrs`, `from_id`, `has_source`, `semantics`, `source_analyzer`, `display`.
- Public modules: `db`, `diagnostics`, `symbols`, `term_search`.
- Publicly re-exported API includes `HasAttrs`, `AttrsWithOwner`, `HasSource`, `Semantics`, `SemanticsScope`, diagnostics, CFG types, paths, name resolution structures, syntax/file position wrappers, macro expansion types, proc macro builders, MIR access, type display helpers, layout errors, language items, visibility, generic IDs, and selected `hir_ty` method-resolution types.
- Negative private imports intentionally prevent broad re-export of some internals, especially `Path` and span maps.

Core entity wrappers:

- `Crate` wraps `base_db::Crate`; exposes root module/file, dependencies, reverse dependencies, cfg options, edition, version/display name, doc root URL, importable dependency search, unstable feature checks, and a private `core` helper.
- `Module` wraps `ModuleId`; exposes name, crate, root/parent/children, path-to-root, visible scope entries, module path resolution, diagnostics, declarations, legacy macros, impls, path finding, doc keyword, and `#[path]` detection.
- `ModuleDef` is a namespace-level enum for `Module`, `Function`, `Adt`, `EnumVariant`, `Const`, `Static`, `Trait`, `TypeAlias`, `BuiltinType`, and `Macro`. It provides module/name/path/diagnostic/generic/body/attrs visibility dispatch.
- ADT wrappers include `Struct`, `Union`, `Enum`, `EnumVariant`, `Adt`, `Variant`, `Field`, tuple-field helpers, instantiated ADT/field variants, `StructKind`, and field-source AST bridging.
- Body wrappers include `AnonConst`, `InferBody`, `ExpressionStoreOwner`, and `DefWithBody`, with APIs for body type, debug HIR/MIR, expression/pattern/binding types, and diagnostics.
- Callable/value wrappers include `Function`, `Param`, `SelfParam`, `Const`, `Static`, `ExternCrateDecl`, `ExternBlock`, `Macro`, `Callable`, `CallableKind`, and internal `Callee`.
- Type and trait APIs include `Type`, `TypeNs`, `Trait`, `TraitRef`, `TraitPredicate`, `PredicatePolarity`, `BuiltinType`, `StaticLifetime`, `FnTrait`, `Impl`, `GenericDef`, `GenericSubstitution`, `GenericParam`, `TypeParam`, `LifetimeParam`, `ConstParam`, and `TypeOrConstParam`.
- IDE-facing scope and source wrappers include `Local`, `LocalSource`, `Label`, `DeriveHelper`, `BuiltinAttr`, `ToolModule`, `InlineAsmOperand`, `ScopeDef`, `Adjustment`, `Adjust`, `AutoBorrow`, and `OverloadedDeref`.
- Cross-cutting traits include `HasVisibility`, `HasCrate`, `HasContainer`, and the beginning of `HasName` plus the `impl_has_name!` macro invocation.

## Control Flow and Behavior

Diagnostics are the densest control-flow area:

- `Module::diagnostics` collects definition-map diagnostics for the current module, macro call diagnostics, recursive inline-module diagnostics, trait item diagnostics, ADT signature/field diagnostics, type alias diagnostics, legacy macro definition diagnostics, and impl diagnostics.
- Impl diagnostics perform coherence/orphan-rule checks, unsafe/safe trait implementation checks, negative impl checks, missing and redundant associated-item checks, specialization-aware missing-item suppression, type-lowering diagnostics, and recursive associated item diagnostics.
- `DefWithBody::diagnostics` collects nested block-module diagnostics, expression-store diagnostics, inference diagnostics, unsafe diagnostics, borrowck diagnostics, local mutability/unused-variable diagnostics, body validation diagnostics, type mismatch diagnostics, missing match arms, tail expression issues, and incorrect-case diagnostics.
- `macro_call_diagnostics`, `emit_macro_def_diagnostics`, `emit_def_diagnostic`, and `emit_def_diagnostic_` translate lower-level expansion/name-resolution diagnostics into public `AnyDiagnostic` variants with precise `InFile` ranges.

Name, visibility, and container control flow are mostly dispatch:

- Most wrapper methods map from public wrapper enums to lower-level IDs and query the database.
- `ModuleDef`, `AssocItem`, `ExternAssocItem`, `GenericDef`, `ScopeDef`, `HasCrate`, `HasContainer`, and `HasVisibility` use explicit match dispatch to preserve the facade boundary.
- Builtin derive impl methods are repeatedly special-cased because they do not always have normal `FunctionId`, `ImplId`, source, or generic-owner representations.

Type and method-resolution flow:

- `Type` stores a `ParamEnvAndCrate` plus `Ty`, so most operations preserve an environment while deriving related types.
- `Type::as_callable`, `Callable`, and `Param` convert function definitions, closures, coroutine closures, fn pointers, and `Fn*` trait implementors into a uniform callable shape.
- `Type::iterate_assoc_items_dyn`, `iterate_method_candidates_split_inherent`, and `iterate_path_candidates_split_inherent` use fast-reject simplified types, inherent impl indices, visible traits, and `MethodResolutionContext` probing to find items.
- `Type` exposes many predicate and projection helpers: reference/raw pointer inspection, array/tuple/ADT/builtin/dyn/impl-trait extraction, `IntoFuture`/`Future`/`Iterator` associated output normalization, trait implementation checks, copy/drop-glue checks, unification/coercion checks, autoderef, layout, and generic parameter walking.

Const/layout/evaluation flow:

- `Const`, `Static`, `AnonConst`, `EnumVariant`, and `Function` expose evaluation through const-eval or MIR interpretation queries.
- `EvaluatedConst` renders allocation data normally or through debug formatting; integer debug rendering manually reads bytes and adds hex output for values at least 10.
- `Layout` wraps `TyLayout` plus `TargetDataLayout` and exposes size, alignment, niches, field offsets, tuple offsets, tail padding, largest padding, and enum tag size.

## State and Data Ownership

Most public types are thin, copyable wrappers over interned IDs:

- `Crate`, `Module`, item wrappers, params, locals, labels, fields, and generic params are immutable handles. The actual state lives in query databases and lower-level arenas.
- `Type<'db>`, `TypeNs<'db>`, `TraitRef<'db>`, `TraitPredicate<'db>`, `Closure<'db>`, `ClosureCapture<'db>`, `Callable<'db>`, and `Layout<'db>` carry database-tied type data or references.
- `ExpressionStoreOwnerId`, `InferBodyId`, `DefWithBodyId`, `GenericDefId`, `AssocItemId`, `ItemContainerId`, and related lower-level IDs are used to bridge public API objects back to query-owned data.
- Source mapping state is accessed through `Body::with_source_map`, `ExpressionStore::with_source_map`, signature source maps, `ast_id_map`, and `HasSource`; this chunk does not own syntax trees directly.
- Scratch state is intentionally local, for example `impl_assoc_items_scratch` in `Module::diagnostics`, `FxHashSet` visited sets in `Type::walk`, and temporary vectors for scope/module/field APIs.

## Dependencies

Major lower-level dependencies:

- `hir_def`: definitions, IDs, lookup, item containers, signatures, expression stores, generic params, nameres diagnostics, module maps, visibility, lang items, layout representation, unstable features, and source mapping.
- `hir_ty`: inference, type lowering diagnostics, trait solving, method resolution, const eval, MIR interpretation, borrow checking, layout, dyn compatibility, closure analysis, built-in derives, autoderef, unification/coercion, and drop glue.
- `hir_expand`: macro IDs/kinds, macro call locations, expansion errors, proc macro kinds, macro file/range wrappers, names, paths, token trees, and attribute templates.
- `base_db`: crate identity, crate origin, crate metadata, dependency data, and all-crates traversal.
- `syntax` and `span`: AST nodes, pointers, syntax ranges, file IDs, editions, and source locations.
- Utility dependencies include `arrayvec` for fixed-small scope item collections, `either`, `itertools`, `rustc_hash::FxHashSet`, `triomphe::Arc`, `stdx`, and `rustc_type_ir`.

## Risks and Notable Edge Cases

- This file is a large facade boundary. Public re-exports intentionally leak some internals; comments warn that broad re-exporting can breach the intended compiler/IDE boundary.
- Builtin derive impl support is threaded through many APIs as exceptional control flow. Code frequently returns empty diagnostics, public visibility, synthetic containers, or special function signatures for these IDs.
- Several APIs contain FIXME/HACK notes: generic argument APIs do not fully handle const generics, some methods leak `TyKind::Param` via `instantiate_identity`, block module container handling is incomplete, some diagnostics are accidentally quadratic, GAT handling in `normalize_trait_assoc_type` is incomplete, and specialization-based missing associated item suppression may produce false negatives.
- `Type::contains_reference` defines a `_variant_id_to_fields` closure that computes field types but then uses a `variant_id_to_fields` closure returning `vec![]`; as visible in this chunk, ADT field traversal appears disabled or intentionally stubbed, so the method may only inspect generic args and direct references.
- `Function::eval` appends stderr using `output.stdout()` a second time instead of a distinct stderr accessor as visible in this chunk. This may be intentional if the output type aliases streams, but it looks suspicious from local context.
- Several code paths use `unwrap`, `expect`, `unreachable!`, or `never!` for assumed invariants: block modules must have parents, macro diagnostic ASTs must exist, local source patterns must be ident patterns, target data layout must be available for layout APIs, and associated item containers must be valid.
- Visibility and crate fallback for builtin types use `Crate::core(db).unwrap_or_else(|| all_crates(db)[0])`; an empty crate graph would panic, though typical callers likely always have at least one crate.
- Some APIs parse or touch syntax in high-level methods (`Local::is_param`, source mapping helpers), so they may be more expensive than pure ID queries.
- `ScopeDef::all_items` collapses `PerNs` into at most three entries and deduplicates identical type/value defs; callers that need raw namespace distinction need to use lower-level APIs.

## Unresolved Cross-Chunk References

- The requested line range ends at line 7256 inside `macro_rules! impl_has_name_no_db`, before the macro body, invocation, explicit `HasName for Param`, `ItemContainer`, `DocLinkDef`, method/path callback traits, path resolution helpers, parameter-environment helpers, `MacroCallIdExt`, and final re-exports visible after this chunk. This report therefore treats those later items as cross-chunk continuation, even though the same source file continues past the requested range.
- `container_id_to_hir` is referenced by `HasContainer` implementations in this chunk but is defined after line 7256.
- `push_ty_diagnostics`, `resolve_absolute_path`, `generic_args_from_tys`, `has_non_default_type_params`, and `param_env_from_*` helpers are referenced throughout this chunk but defined after the requested range.
- Macro-generated `HasName` implementations for no-db name types begin in this chunk but are not complete within the requested range.
- Many trait impls from `from_id`, `has_source`, `attrs`, and display modules are required for conversions and methods used here but are outside this file chunk.


### chunk_76a5968fdf96_0002 lines 7257-7470

# Chunk Research: chunk_76a5968fdf96_0002

Source path: `sources/rust/src/tools/rust-analyzer/crates/hir/src/lib.rs`
Line range: 7257-7470

## Scope

This chunk is the tail of `hir`'s public facade and internal helper section. It starts inside the `impl_has_name_no_db!` macro expansion body, then covers name extraction helpers, HIR container conversion, doc-link target representation, type-diagnostic forwarding, callback traits for method/path candidate iteration, absolute-path resolution, generic-argument construction, trait-environment helpers, a public macro-call-location extension trait, and final `hir_ty` re-exports.

The code is mostly glue between high-level `hir` wrapper types and lower-level crates such as `hir_def`, `hir_ty`, `hir_expand`, `base_db`, and the chalk/next-solver type machinery. There are no user-facing algorithms here beyond the absolute path lookup helper; most functions normalize IDs, construct environment structs, or adapt callbacks.

## APIs Defined In This Chunk

- `impl HasName for $ty` generated by `impl_has_name_no_db!` for types whose inherent `name()` method does not need a database. The actual invocation in this chunk covers `TupleField`, `StaticLifetime`, `BuiltinType`, and `BuiltinAttr`.
- `impl HasName for Param<'_>` delegates to `Param::name(db)`, unlike the no-db types.
- `fn container_id_to_hir(ItemContainerId) -> ItemContainer` converts lower-level `hir_def::ItemContainerId` variants into public HIR wrapper variants.
- `pub enum ItemContainer` exposes possible owner containers: `Trait`, `Impl`, `Module`, `ExternBlock`, and `Crate`.
- `pub enum DocLinkDef` defines the subset of IDE definitions accepted as rustdoc link targets: `ModuleDef`, `Field`, and trait `SelfType`.
- `fn push_ty_diagnostics(...)` converts `TyLoweringDiagnostic` values into `AnyDiagnostic` values through `AnyDiagnostic::ty_diagnostic`.
- `pub trait MethodCandidateCallback` has separate hooks for inherent and trait methods, both returning `ControlFlow<()>`; any `FnMut(Function) -> ControlFlow<()>` implements it by routing both hooks to the same closure.
- `pub trait PathCandidateCallback` mirrors the method callback shape for associated items, with inherent and trait item hooks; any `FnMut(AssocItem) -> ControlFlow<()>` implements it.
- `pub fn resolve_absolute_path<'a, I>(db, segments)` resolves an absolute path represented as `Symbol` segments and returns an iterator of matching `ItemInNs`.
- `fn as_name_opt(name: Option<impl AsName>) -> Name` converts optional syntax/name-like values to a `Name`, using `Name::missing` when absent.
- `fn generic_args_from_tys(interner, def_id, args) -> GenericArgs` builds solver generic arguments for an item by consuming supplied type arguments for type parameters and filling all other parameters with error generic arguments.
- `fn has_non_default_type_params(db, generic_def) -> bool` reports whether a generic definition has any type parameter lacking a default.
- `fn param_env_from_resolver(db, resolver) -> ParamEnvAndCrate`, `fn param_env_from_has_crate(db, id) -> ParamEnvAndCrate`, `fn body_param_env_from_has_crate(db, id) -> ParamEnvAndCrate`, and `fn empty_param_env(krate) -> ParamEnvAndCrate` centralize construction of type-checking parameter environments plus crate context.
- `pub trait MacroCallIdExt` exposes `loc(self, db) -> hir_expand::MacroCallLoc` for `span::MacroCallId`; the implementation converts to `hir_expand::MacroCallId` before calling `loc`.
- `pub use hir_ty::next_solver` and `pub use hir_ty::setup_tracing` re-export lower-level type-solver and tracing entry points from the `hir` crate.

## Control Flow

`container_id_to_hir` is a direct `match` over all known `ItemContainerId` variants. The only special conversion is `ImplId(id)` into `ItemContainer::Impl(id.into())`; other variants wrap the raw ID in the corresponding public HIR newtype.

`push_ty_diagnostics` extends an accumulator in one pass over existing type-lowering diagnostics. Each diagnostic is passed to `AnyDiagnostic::ty_diagnostic`; diagnostics that cannot be mapped to an `AnyDiagnostic` for the supplied source map are dropped through `filter_map`.

The callback trait blanket impls intentionally erase the inherent-vs-trait distinction for simple closures. More specialized callback implementors can observe which path produced a candidate by implementing the trait methods separately. Returning `ControlFlow::Break(())` from any hook lets upstream search code short-circuit; that upstream iteration is outside this chunk.

`resolve_absolute_path` is the main nontrivial control flow:

1. It consumes the first path segment as a crate display-name symbol. If there is no first segment, the returned iterator is empty.
2. It scans `all_crates(db)` and keeps only crates whose `extra_data(db).display_name` exists and whose crate-name symbol equals the first segment.
3. For each matching crate, it starts at that crate's root `crate_def_map` module.
4. It walks all remaining non-final segments using `with_position().peekable()` and `next_if`; each intermediate segment must resolve in the module scope's type namespace to a `ModuleDefId::ModuleId`.
5. If any intermediate segment is missing or is not a module, that crate candidate returns `None`.
6. The final segment is looked up in the last module scope, and all namespace items from the scope resolution are converted into `ItemInNs`.
7. Per-crate iterators are collected into a `Vec` inside the closure and flattened by the returned iterator.

`generic_args_from_tys` delegates parameter ordering to `GenericArgs::for_item`. For each parameter ID, it consumes the next supplied type only when the parameter is a `GenericParamId::TypeParamId`; lifetime, const, or missing type arguments become `next_solver::GenericArg::error_from_id(interner, id)`.

`has_non_default_type_params` loads generic parameter metadata and default arguments, filters to type parameters, maps local IDs back to `TypeOrConstParamId`, converts them to solver parameter indices with `hir_ty::type_or_const_param_idx`, and returns true if any corresponding default slot is absent.

The parameter-environment helpers are simple constructors. `param_env_from_resolver` handles the no-generic-definition case by using `ParamEnv::empty`; the ID-based helpers always ask the database for `trait_environment(...)`; `empty_param_env` constructs an explicitly empty environment for a known crate.

## State And Data Effects

This chunk does not mutate persistent compiler state. Effects are limited to allocation/extension of local data structures and database queries:

- `push_ty_diagnostics` mutates only the supplied `Vec<AnyDiagnostic<'db>>` accumulator.
- `resolve_absolute_path` performs crate and definition-map database reads and allocates a `Vec` of per-crate item iterators before flattening. It consumes the incoming segment iterator's first item and clones the remaining iterator for each matching crate.
- `generic_args_from_tys` consumes the provided type-argument iterator and constructs a `GenericArgs<'db>` value using the supplied `DbInterner`.
- The parameter-environment helpers query cached Salsa-style database inputs/derived values such as `trait_environment`, generic parameters, defaults, crate data, and resolver crate context.
- `MacroCallIdExt::loc` is a read-only ID conversion and location lookup through `hir_expand`.

The state encoded in returned values is important: `ParamEnvAndCrate` pairs trait obligations/where-clauses with the crate in which type solving or display occurs, while `GenericArgs` preserves solver-compatible parameter ordering and inserts error placeholders for unavailable arguments.

## Dependencies

The chunk depends on public HIR wrapper types and internal IDs defined earlier in `hir/src/lib.rs` and lower-level crates:

- Name handling depends on `HasName`, `Name`, `AsName`, and inherent `name()` methods for HIR wrapper types. The `HasName` trait and the full macro invocation context start before this chunk.
- Container conversion depends on `hir_def::item_scope::ItemContainerId`-style variants and public wrappers `ExternBlock`, `Module`, `Impl`, `Trait`, and `Crate`.
- Diagnostics depend on `AnyDiagnostic`, `TyLoweringDiagnostic`, `ExpressionStoreSourceMap`, and `HirDatabase`.
- Candidate callback traits depend on `Function`, `AssocItem`, and `std::ops::ControlFlow`; actual candidate enumeration is in other methods/chunks.
- Absolute path resolution depends on `Symbol`, `all_crates`, `crate_def_map`, crate `extra_data`, `display_name`, `Name::new_symbol_root`, module scopes, `ModuleDefId`, `ItemInNs`, and `itertools::Position`/`with_position`.
- Generic argument helpers depend on `DbInterner`, `SolverDefId`, `Ty<'db>`, `GenericArgs`, `GenericParamId`, `next_solver::GenericArg`, `GenericDefId`, `GenericParams`, `TypeOrConstParamData`, `TypeOrConstParamId`, and `hir_ty::type_or_const_param_idx`.
- Parameter-environment construction depends on `Resolver`, `ParamEnv`, `ParamEnvAndCrate`, `hir_def::HasModule`, `ExpressionStoreOwnerId`, and `HirDatabase::trait_environment`.
- Macro-call location lookup depends on `span::MacroCallId`, `hir_expand::MacroCallId`, and `hir_expand::MacroCallLoc`.

## Risks And Invariants

- The chunk begins inside the generated `impl HasName for $ty` macro body. Any review of name support must include the preceding macro header and the large prior `impl_has_name!` invocation to know the full `HasName` coverage.
- `impl_has_name_no_db!` assumes the target type's inherent `name()` method is cheap and database-independent. Accidentally using it for a type whose name requires database lookup would force awkward inherent APIs or incorrect name results.
- `Param<'_>` has both a trait method and an inherent `name(db)` with the same name. The implementation relies on Rust method resolution calling the inherent method in `self.name(db)`; changing `Param` APIs could make this delegation fragile.
- `ItemContainer::Crate` has no corresponding arm in `container_id_to_hir`, because `ItemContainerId` variants in this match do not include crate roots. Callers needing crate containers must construct that variant separately.
- `DocLinkDef` intentionally mirrors only a subset of `ide_db::Definition`. Adding doc-link targets elsewhere requires keeping this enum and conversion logic in sync.
- `push_ty_diagnostics` silently drops diagnostics that cannot be mapped through the source map. That is appropriate for unavailable source locations but can hide lowering issues if source maps regress.
- Blanket callback implementations collapse inherent and trait candidates into one closure, so users who need provenance must implement the full callback trait instead of passing a closure.
- `resolve_absolute_path` matches crates by display name, not by dependency graph visibility from a specific module. Multiple crates with the same display name can all contribute results, and crates without display names are ignored.
- `resolve_absolute_path` only permits intermediate path segments that resolve as modules in the type namespace. Paths through associated items, enum variants, traits, type aliases, or value namespaces are not traversed by this helper.
- The final segment returns all `iter_items()` from the scope resolution, so callers must handle namespace ambiguity.
- The internal `collect::<Vec<_>>()` in `resolve_absolute_path` is needed to return iterators built inside the closure, but it also means matching crates are eagerly gathered before final flattening.
- `generic_args_from_tys` only consumes supplied arguments for type parameters; const and lifetime parameters always receive error placeholders. Extra supplied type arguments beyond the number of type parameters are ignored.
- `has_non_default_type_params` relies on the index returned by `hir_ty::type_or_const_param_idx` lining up with `db.generic_defaults(generic_def)`. Any mismatch between parameter enumeration and defaults layout would cause false positives or false negatives.
- The parameter-environment helpers must use the correct owner kind: generic definitions use `GenericDefId` converted to `ExpressionStoreOwnerId`, while bodies use `ExpressionStoreOwnerId` directly. Mixing these can lose relevant predicates or use the wrong crate context.
- `MacroCallIdExt` is public despite its FIXME. External users may come to rely on this exposed conversion/location API, making future cleanup harder.

## Unresolved Cross-Chunk References

- The definition of `HasName`, the larger `impl_has_name!` macro invocation, and the beginning of `impl_has_name_no_db!` are immediately before this line range.
- Actual callers of `container_id_to_hir`, `push_ty_diagnostics`, callback traits, `generic_args_from_tys`, and parameter-environment helpers are outside this chunk and determine the user-visible behavior.
- The concrete structures behind `Resolver`, `ParamEnvAndCrate`, `GenericArgs`, `GenericParams`, and `ExpressionStoreSourceMap` live in `hir_ty`, `hir_def`, or earlier/later parts of `hir/src/lib.rs`.
- `resolve_absolute_path` depends on module-scope semantics from `hir_def`; this chunk does not define how scope resolution combines type/value/macro namespaces or what `iter_items()` yields.
- The FIXME on `MacroCallIdExt` points to an unresolved API boundary issue: this chunk exposes macro expansion internals, but the intended replacement API is not visible here.

