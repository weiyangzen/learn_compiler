# Research: sources/rust/compiler/rustc_ast_lowering/src/lib.rs

## Purpose

`lib.rs` is the root of the `rustc_ast_lowering` crate. It defines the shared lowering context, crate-level AST-to-HIR query entry points, owner indexing, HIR owner metadata construction, ID/span lowering rules, resolver adapters, attribute lowering, type/lifetime/generic lowering, const-argument lowering, and common HIR builder helpers used by specialized modules.

## Important APIs and Data Structures

- `LoweringContext<'a, 'hir>` is the central mutable state for lowering one HIR owner. It stores `TyCtxt`, resolver data, the HIR arena, current owner, bodies, attributes, child owners, trait map, generated impl-trait params/bounds, local ID maps, generated `NodeId`/`LocalDefId` state, scope flags, feature allow-lists for desugarings, delayed lints, and attribute parser state.
- `LoweringContext::new()` initializes the lowering state from `TyCtxt` and `ResolverAstLowering`.
- `SpanLowerer` and `lower_span()` attach owner-relative parents to spans under incremental compilation.
- `ResolverAstLoweringExt` adds convenience accessors for legacy const generic arguments, import resolutions, label/lifetime resolutions, extra lifetime params, delegation info, owner def ids, and lifetime-elision permission.
- `AstOwner<'a>` records which AST node owns a HIR owner: crate, item, associated item, foreign item, or non-owner.
- Query entry points are `lower_to_hir()` for the full crate and `lower_delayed_owner()` for delayed delegation owners.
- Lowering mode enums include `ParamMode`, `AllowReturnTypeNotation`, `GenericArgsMode`, `ImplTraitContext`, `ImplTraitPosition`, `FnDeclKind`, `TryBlockScope`, `RelaxedBoundPolicy`, and `RelaxedBoundForbiddenReason`.
- Core methods include `create_def()`, `lower_node_id()`, `next_id()`, `with_hir_id_owner()`, `make_owner_info()`, `lower_res()`, `lower_attrs*()`, `lower_ty*()`, `lower_fn_decl()`, `lower_coroutine_fn_ret_ty()`, `lower_generic_param*()`, `lower_trait_ref()`, `lower_param_bound()`, `lower_lifetime*()`, and const lowering helpers.

## Control Flow

`lower_to_hir()` first forces prerequisite queries, steals resolver and AST data, indexes all AST owners with `index_crate()`, initializes the HIR owners table, and asks `ItemLowerer` to lower each owner. Delegation owners are recorded as delayed and skipped in the first pass. After optional HIR hashing, the resolver and crate are stored for delayed lowering and a `mid_hir::Crate` is returned.

`lower_delayed_owner()` reuses the delayed resolver and crate, reindexes the crate, lowers the requested owner into a temporary map, then feeds all produced delayed owners back into the query system. This keeps delegation lowering separate from the immutable full-crate owner table.

Within an owner, `with_hir_id_owner()` swaps in owner-specific state, initializes local HIR ID allocation, runs the lowering closure, packages the result with `make_owner_info()`, restores the caller state, and appends the completed owner to `children`. `make_owner_info()` sorts bodies, computes owner hashes and attribute hashes, indexes HIR nodes, and allocates `hir::OwnerInfo`.

Most lowerers preserve AST IDs by calling `lower_node_id()` exactly when a real AST node becomes HIR. Generated HIR nodes use `next_id()`, and generated AST-like definitions use `next_node_id()` plus `create_def()`. Resolutions from the resolver are translated through `lower_res()`, which maps local `NodeId` references to owner-local `HirId`s when available and falls back to `Res::Err` for cross-owner erroneous locals.

Type and generic lowering is structured by context enums. `ImplTraitContext` determines whether `impl Trait` becomes universal generics, opaque type definitions, feature-gated forms, or diagnostics. Function declarations lower parameter types and return types with `FnDeclKind`-specific rules; async/gen function returns are transformed to opaque future/iterator-style HIR through `lower_coroutine_fn_ret_ty()`.

Const arguments have split paths. Trivial const-param paths can lower directly to `ConstArgKind::Path`; more complex expressions become anonymous constants unless `min_generic_const_args` permits direct structured const arguments such as tuple calls, arrays, structs, paths, literals, and inference.

## Dependencies

The file depends on `rustc_ast`, `rustc_hir`, `rustc_middle`, `rustc_span`, `rustc_session`, `rustc_attr_parsing`, stable hashing infrastructure, sorted maps, indexes, diagnostic types, and the local lowering submodules `asm`, `block`, `contract`, `delegation`, `errors`, `expr`, `format`, `index`, `item`, `pat`, `path`, and `stability`.

It also relies on resolver-produced maps for owner IDs, partial resolutions, lifetime resolutions, import resolutions, trait candidates, disambiguators, and feature-sensitive lifetime elision data.

## Integration Points

`lib.rs` is the integration hub for all specialized lowering modules. It declares the modules, exposes the shared `LoweringContext`, and provides common helpers used by `item.rs`, `pat.rs`, `path.rs`, `expr.rs`, `block.rs`, and others.

The compiler query system calls `lower_to_hir()` to produce `rustc_middle::hir::Crate`. Later HIR queries consume owner tables, owner hashes, `OwnerInfo`, body maps, attribute maps, trait maps, delayed lints, and delayed resolver data produced here. The resolver integrates through `ResolverAstLowering` and the type context integrates through arena allocation, lang items, feature gates, def creation, and hashing.

## Risks

ID discipline is critical. `lower_node_id()` must only be called for HIR nodes that are actually emitted, must not be called twice for the same AST `NodeId`, and must correctly register non-owner children. Generated IDs from `next_id()` and `next_node_id()` must not collide with resolver IDs.

Owner state swapping in `with_hir_id_owner()` is subtle. Any state not saved and restored can leak attributes, bodies, impl-trait parameters, delayed lints, scopes, or trait maps between owners.

Span handling affects incremental compilation and diagnostics. Lowering should preserve source spans while adding owner parents only when incremental compilation is active; desugared spans must be marked with the appropriate `DesugaringKind` and internal unstable allow-list.

Feature-gated and recovery paths must still produce coherent HIR. Examples include misplaced `impl Trait`, return type notation, complex const arguments, generic defaults in binders, unresolved lifetimes, and relaxed bounds.

## Test and Build Signals

Build signals include successful compilation of `rustc_ast_lowering`, HIR indexing, stable hashing, and query execution for both normal and delayed-owner lowering. Debug builds should pass duplicate `NodeId` assertions and owner-local indexing assertions.

Compiler tests should exercise lifetime elision in paths, generic defaults in binders, `impl Trait` in all allowed and disallowed positions, RPIT and async/gen function returns, const generic argument forms with and without `min_generic_const_args`, relaxed bounds, attribute parsing and delayed lints, incremental span parents, and HIR dump stability.
