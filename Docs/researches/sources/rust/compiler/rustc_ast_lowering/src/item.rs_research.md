# Research: sources/rust/compiler/rustc_ast_lowering/src/item.rs

## Purpose

`item.rs` lowers AST owners and item-like syntax into HIR owner nodes. It covers crate modules, items, imports, foreign items, ADT variants and fields, trait items, impl items, function bodies, function headers, ABI lowering, generic/where-clause lowering, opaque type definition metadata, and coroutine-body argument desugaring for async/gen functions.

## Important APIs and Data Structures

- `Owners<'a, 'hir>` abstracts the destination for lowered owners, either the primary `IndexVec<LocalDefId, hir::MaybeOwner<'hir>>` during full-crate lowering or an `FxIndexMap` during delayed delegation lowering.
- `ItemLowerer<'a, 'hir>` binds `TyCtxt`, resolver data, the AST owner index, and owner storage; `lower_node()` dispatches each indexed `AstOwner`.
- `LoweringContext::lower_mod()`, `lower_item_ref()`, `lower_item()`, and `lower_item_kind()` are the main module/item lowering entry points.
- `lower_use_tree()` splits nested import trees into HIR `Use` items and `ListStem` placeholders.
- `lower_foreign_item()`, `lower_variant()`, `lower_variant_data()`, and `lower_field_def()` handle extern blocks and ADT payload definitions.
- `lower_trait_item()` and `lower_impl_item()` build `hir::TraitItem` and `hir::ImplItem` nodes, including defaultness, associated constants/types/functions, delegation, and trait-impl metadata.
- Body helpers include `record_body()`, `lower_param()`, `lower_fn_body()`, `lower_const_body()`, `lower_maybe_coroutine_body()`, and `lower_coroutine_body_with_moved_arguments()`.
- Signature and item metadata helpers include `lower_method_sig()`, `lower_fn_header()`, `lower_abi()`, `lower_extern()`, `lower_constness()`, `lower_safety()`, `lower_impl_restriction()`, `lower_generics()`, `lower_define_opaque()`, and `lower_where_predicate()`.

## Control Flow

Full-crate lowering calls `ItemLowerer::lower_node()` for each owner found by `lib.rs` indexing. `lower_node()` ignores `NonOwner`, lowers the crate by lowering its root module, and wraps items, associated items, and foreign items in a fresh `LoweringContext` owner via `with_lctx()`.

`lower_item()` assigns the owner HIR id, lowers attributes with generated EII attributes, then delegates to `lower_item_kind()`. The item-kind match handles common Rust item forms: extern crates and use trees, statics and constants, const blocks, functions, modules, foreign modules, global asm, type aliases, ADTs, impls, traits, trait aliases, macro definitions, and delegation. Most generic items call `lower_generics()` so generic predicates are collected before the enclosed type/body-specific lowering runs, then synthetic `impl Trait` params and bounds are appended afterward.

Imports have special control flow. `lower_item_ref()` initially returns the root import owner and recursively adds owners for nested use-tree nodes. `lower_use_tree()` folds accumulated prefixes into simple and glob imports, but for nested imports it creates child owners with `with_hir_id_owner()` for each nested use and returns a `ListStem` item for the syntactic stem.

Function-like items lower bodies before or alongside signatures depending on coroutine needs. `lower_maybe_coroutine_body()` creates a diverging fake body for missing bodies with errors, directly lowers normal bodies, or wraps async/gen bodies through `lower_coroutine_body_with_moved_arguments()`. That coroutine helper rewrites parameters into generated `__argN` locals and let-statements so the future owns arguments and preserves drop order, then creates a desugared coroutine expression around the user body.

Trait and impl associated items share the same owner machinery but diverge in kind construction. Trait methods without bodies become `TraitFn::Required` with parameter idents; methods with bodies become `TraitFn::Provided`; impl methods become `ImplItemKind::Fn`. Trait impl items also resolve pin-drop sugar and record the implemented trait item def id.

## Dependencies

This file depends heavily on AST types from `rustc_ast`, HIR types and attribute kinds from `rustc_hir`, resolver lowering data from `rustc_middle::ty::ResolverAstLowering`, `TyCtxt`, `LocalDefId`, `DefKind`, `Res`, spans/symbols from `rustc_span`, ABI support from `rustc_abi`, diagnostics from `rustc_errors`, and local modules `errors`, `stability`, `delegation`, `contract`, `expr`, `path`, and `pat` through `LoweringContext` methods.

## Integration Points

`lib.rs` constructs `ItemLowerer` in `lower_to_hir()` and `lower_delayed_owner()`, and `item.rs` feeds back completed `hir::MaybeOwner` values through `LoweringContext::children`. The file is the bridge between resolver-owned AST indexing and the final HIR owner table consumed by later compiler queries.

Item lowering calls into `path.rs` for `lower_qpath()`, `lower_use_path()`, and path segment lowering; into `pat.rs` for parameters and coroutine let patterns; into expression/block/asm/contract/delegation modules for bodies and desugarings; and into `stability.rs` for ABI feature gating. It also produces `define_opaque`, delayed lints, trait maps, bodies, and attribute maps that `lib.rs::make_owner_info()` packages into owner metadata.

## Risks

HirId and LocalDefId ownership are the highest-risk area. Nested imports, generated coroutine locals, tuple/unit constructors, opaque types, anonymous constants, and delegation-created nodes all allocate or alias IDs; duplicate or unused IDs can trip HIR validation or misassociate later compiler data.

Lowering order matters for generics and lifetimes. Impl headers are lowered before impl items so in-band lifetime behavior remains correct, and `lower_generics()` assumes `impl_trait_defs` and `impl_trait_bounds` are empty on entry and consumed on exit.

Coroutine lowering is semantically sensitive because generated let-statements preserve argument capture and drop order. Small changes can affect async fn ABI, drop timing, rustdoc parameter display, and `track_caller` forwarding.

Diagnostics and feature behavior are mixed into lowering. ABI validation, default field values, opaque type restrictions, EII metadata, pin-drop sugar, and associated item defaultness all need to emit errors while still producing recoverable HIR.

## Test and Build Signals

Useful build signals are successful `rustc_ast_lowering` compilation and HIR validation with debug assertions for duplicate `NodeId` lowering. Targeted compiler tests should cover nested `use` trees, ADT variants and field defaults, extern items and unsupported ABIs, trait/impl associated items, type aliases with split where clauses, opaque types in aliases and associated types, async/gen functions with complex parameter patterns, delegation items, and pin-drop sugar errors.

Runtime/query signals include stable owner hashes, sorted body maps, correct attribute attachment to owners and constructor aliases, absence of delayed-bug diagnostics in valid code, and correct lowering output for HIR pretty-print or `-Z unpretty=hir-tree` comparisons.
