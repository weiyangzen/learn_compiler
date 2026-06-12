# Research: sources/rust/compiler/rustc_hir_analysis/src/collect/type_of/opaque.rs

## Purpose
`type_of/opaque.rs` finds and validates the hidden types that define opaque `impl Trait` aliases. It supports type alias impl Trait, impl Trait in associated types, return-position impl Trait, async fn opaques, and RPITIT-style definitions by locating defining uses and extracting hidden type constraints from either HIR typeck or MIR borrowck results.

## Important APIs/Data Structures
- `find_opaque_ty_constraints_for_impl_trait_in_assoc_type()` searches associated consts and functions in the enclosing impl for defining uses of an opaque nested in an associated type.
- `find_opaque_ty_constraints_for_tait()` walks the crate's top-level module to find TAIT defining uses.
- `find_opaque_ty_constraints_for_rpit()` resolves hidden types for return-position or async opaque types from the owning function.
- `TaitConstraintLocator` is a HIR visitor that checks each item with typeck results and records the first hidden type found for the target opaque.
- `insert_found()` merges hidden type discoveries and converts mismatches into an error hidden type using `DefinitionSiteHiddenType::build_mismatch_error`.
- `non_defining_use_in_defining_scope()` reports cases where an item was in the defining scope but did not actually constrain the opaque.
- `DefiningScopeKind` selects whether hidden types come from `typeck` tables or `mir_borrowck` results.

## Control Flow
TAIT and impl-trait-in-associated-type entrypoints construct a `TaitConstraintLocator` for the opaque `LocalDefId`. TAIT walks the top-level module and checks each item, impl item, and trait item. Impl Trait in associated type first climbs out of nested opaque parents to find the containing impl, then checks only associated consts and functions of that impl because associated types have no bodies.

`TaitConstraintLocator::check()` skips items with no typeck results or with no `opaque_types_defined_by` entry for the target opaque. It also handles functions whose return type is `_`, because those already produce diagnostics and should not cascade into non-defining-use errors. In HIR typeck mode it reads `typeck(item_def_id).hidden_types`; in MIR borrowck mode it reads `tcx.mir_borrowck(item_def_id)` and falls back to HIR typeck error state when borrowck finds no hidden type.

`find_opaque_ty_constraints_for_rpit()` is narrower: it first verifies that the owner declares the opaque in `opaque_types_defined_by`, then reads the hidden type directly from the owner typeck or borrowck result. If HIR typeck mode finds no hidden type under the old solver path, it preserves compatibility by using `()`. MIR borrowck mode falls back to the HIR typeck opaque type unless an error was reported.

## Dependencies
- Depends on `TyCtxt` queries: `has_typeck_results`, `opaque_types_defined_by`, `typeck`, `mir_borrowck`, `type_of_opaque_hir_typeck`, `associated_item_def_ids`, and HIR traversal.
- Uses `ty::DefinitionSiteHiddenType`, `EarlyBinder<Ty>`, and `DefiningScopeKind`.
- Emits `UnconstrainedOpaqueType` from `errors.rs` and non-defining-use diagnostics from `rustc_trait_selection::opaque_types`.
- Integrates with HIR nodes for items, impl items, trait items, foreign items, function signatures, and opaque origins selected by `type_of.rs`.

## Integration Points
- Called exclusively by `type_of.rs` for opaque `type_of` in HIR typeck and MIR borrowck phases.
- Hidden type maps produced by typeck and borrowck must agree; mismatches are diagnosed here before the opaque query returns.
- `resolve_bound_vars.rs` determines opaque captured lifetime parameters that shape the opaque identity and hidden type arguments.
- `errors.rs` owns the user-facing unconstrained opaque type diagnostic.

## Risks
- Walking the entire top-level module for TAIT is intentionally broad; performance and query dependencies matter for large crates.
- Multiple defining uses must produce the same hidden type. If equality comparison or mismatch reporting changes, diagnostics and error recovery can regress.
- The old-solver fallback to `()` for unresolved RPIT hidden types is compatibility-sensitive and guarded by solver assertions.
- Borrowck and HIR typeck modes have different availability and error behavior; incorrect fallback can mask real missing constraints or create query cycles.
- Impl Trait in associated type depends on correctly identifying the enclosing impl after nested opaque parents.

## Test/Build Signals
- UI tests should cover unconstrained TAIT, unconstrained impl Trait in associated type, hidden type mismatches across defining uses, and stranded opaque types.
- RPIT and async fn tests should exercise both normal hidden type discovery and no-hidden-type fallback paths.
- Tests involving `_` return types plus opaque returns should confirm only the intended diagnostics are emitted.
- Compiler query tests or bootstrap should catch invalid foreign-item handling and incorrect parent-kind assumptions.
