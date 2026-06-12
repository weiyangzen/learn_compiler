# Research: sources/rust/compiler/rustc_hir_analysis/src/collect/type_of.rs

## Purpose
`type_of.rs` implements the `type_of` query for HIR-owned definitions in `rustc_hir_analysis`. It lowers item, trait item, impl item, foreign item, constructor, field, closure, anonymous const, const block, generic parameter, and opaque type nodes into `ty::Ty` values wrapped in `ty::EarlyBinder`, while preserving diagnostics for placeholder item types and feature-gated inherent associated types.

## Important APIs/Data Structures
- `type_of(tcx, def_id)` is the main query implementation for local HIR definitions.
- `type_of_opaque()` handles opaque type origins for MIR borrowck defining-scope constraints and delegates hidden type discovery to `type_of/opaque.rs`.
- `type_of_opaque_hir_typeck()` is the HIR typeck variant of opaque hidden type discovery.
- `anon_const_type_of()` determines anonymous const types from their parent context, including const args, enum discriminants, and default field values.
- `const_arg_anon_type_of()` covers const argument anon consts for array lengths, repeat expressions, pattern types, and unresolved path const args.
- `infer_placeholder_type()` improves `_` placeholder diagnostics for consts, statics, and associated constants by consulting typeck results and stashed parser diagnostics.
- `type_alias_is_lazy()` detects lazy type aliases either from the feature gate or from TAIT syntax in the alias body.

## Control Flow
The main query first handles RPITIT special cases. Impl-side synthetic associated types are resolved from `collect_return_position_impl_trait_in_trait_tys`; trait-side RPITIT definitions return an opaque type instantiated with identity args. For all other nodes, it constructs an `ItemCtxt` and matches on the HIR node for `def_id`.

Functions and methods return `Ty::new_fn_def` with identity arguments. ADTs return `Ty::new_adt`, tuple constructors return function definitions, unit and struct variants reuse the parent ADT type, fields lower their declared type, and closures/global asm read node types from typeck results. Consts, statics, and associated constants either lower their declared type or call `infer_placeholder_type()` when the item signature contains a suggestable infer type. Statics and foreign statics additionally call `check_static_item()` without the `Sync` check to avoid cycles.

Opaque type nodes call `tcx.type_of_opaque(def_id)` and unwrap the binder with identity instantiation. `type_of_opaque()` and `type_of_opaque_hir_typeck()` switch on `OpaqueTyOrigin`: TAITs, impl Trait in associated type, and return-position/async opaques all use the relevant helper in the sibling `opaque` module with either `MirBorrowck` or `HirTypeck` as the defining-scope source.

At the end of `type_of()`, `ItemCtxt::check_tainted_by_errors()` can replace a non-error output with an error type if lowering recorded diagnostics. This prevents later compiler stages from operating on a type produced after failed lowering.

## Dependencies
- Depends on HIR node variants from `rustc_hir`, `TyCtxt` queries, and `rustc_middle::ty` constructors.
- Uses `ItemCtxt` and `HirTyLowerer` from collection/lowering code to lower HIR types and generic arguments.
- Uses `check_static_item()` from wfcheck to validate static scalar requirements early enough for MIR.
- Uses `type_of/opaque.rs` for hidden type constraint discovery.
- Emits diagnostics via `crate::errors::SelfInImplSelf`, placeholder helpers from collection, and feature errors for inherent associated types.

## Integration Points
- This is a central query consumed by later type checking, MIR construction, borrow checking, trait solving, and metadata loading.
- Opaque type handling integrates directly with the hidden type maps produced by HIR typeck and MIR borrowck.
- `resolve_bound_vars.rs` provides lifetime and binder information used by HIR type lowering before `type_of` can safely lower signatures.
- `errors.rs` supplies the diagnostic structs used for invalid `Self` in impl self types and placeholder type reporting.
- Feature gates affect returned types for inherent associated types and lazy type aliases.

## Risks
- Adding a new HIR node that owns a `LocalDefId` requires updating this match; otherwise the query will `bug!`.
- Placeholder inference intentionally emits an error type after suggesting a concrete type, so callers must not assume inferred placeholder item types are usable.
- Static validation skips the `Sync` check to avoid cycles; moving that logic can create query cycles or change MIR assumptions.
- RPITIT handling depends on accurate `opt_rpitit_info`, trait item mapping, and hidden type collection. A missing mapping produces an error type.
- Anonymous const typing is parent-sensitive; new anon const contexts need explicit handling to avoid erroneous fallback errors.

## Test/Build Signals
- Query and compiler bootstrap builds should catch missing node coverage through `bug!` paths.
- UI tests for const/static `_` item signatures should verify improved suggestions and unnamed inferred type notes.
- Tests for RPIT, RPITIT, TAIT, async fn opaque returns, and impl Trait in associated types should verify both HIR typeck and MIR borrowck query modes.
- Static and foreign static tests should confirm invalid scalar/reference assumptions are rejected before MIR issues.
- Feature-gate tests should cover inherent associated types and lazy type aliases.
