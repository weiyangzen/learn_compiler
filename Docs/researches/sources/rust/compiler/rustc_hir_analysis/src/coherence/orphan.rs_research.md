# Research: sources/rust/compiler/rustc_hir_analysis/src/coherence/orphan.rs

## Purpose

`orphan.rs` enforces Rust's orphan rules for trait impls: an impl must either implement a local trait or involve a suitably local self/input type that covers generic parameters. It also applies additional restrictions for auto-trait impls and emits compatibility lints for formerly accepted uncovered type parameters.

## Important APIs/Data Structures

- `orphan_check_impl(tcx, impl_def_id)` is the query entry point registered by coherence.
- `orphan_check(tcx, impl_def_id, mode)` runs the trait-selection orphan algorithm in either `Proper` or `Compat` mode.
- `emit_orphan_check_error` converts `OrphanCheckErr` into user diagnostics.
- `lint_uncovered_ty_params` emits `UNCOVERED_PARAM_IN_PROJECTION` when compat mode accepts an impl rejected by proper mode.
- `UncoveredTyParamCollector` maps inference variables from orphan checking back to generic parameter `DefId`s.

## Control Flow

`orphan_check_impl` fetches and validates the impl trait ref, runs proper orphan checking, and if it fails retries in compatibility mode. Compat-only uncovered parameters become lints; failures in both modes become hard orphan errors.

`orphan_check` immediately accepts local traits. For foreign traits it creates a coherence-mode inference context, instantiates impl generics with fresh inference variables, lazily normalizes aliases where possible, and calls `traits::orphan_check_trait_ref` with the requested mode. Errors are then remapped from inference variables back to original generic params or identity arguments for diagnostics.

After the general orphan check, auto-trait impls receive extra soundness restrictions. Local auto traits may be implemented broadly, but not for trait objects or unsized generic blanket forms that would make object auto-trait reasoning unsound. Nonlocal auto traits are only allowed for local nominal ADTs or foreign types; primitive, tuple, pointer, alias, projection, opaque, dynamic, and other nonlocal shapes are rejected.

## Dependencies

The file depends on rustc inference contexts, trait-selection orphan checking, type visitors, typing modes, alias normalization, lint definitions, diagnostics, and type classification through `TyCtxt`. It uses `crate::errors` for all emitted orphan and auto-trait diagnostics.

## Integration Points

`coherence/mod.rs` registers and calls `orphan_check_impl` as part of every local trait impl's coherent-trait check. The result protects downstream specialization, method lookup, and cross-crate coherence assumptions. The compatibility lint integrates with the builtin lint `UNCOVERED_PARAM_IN_PROJECTION`.

## Risks

The orphan rules are cross-crate coherence boundaries, so accepting too much can permit overlapping impls between crates. The proper-versus-compat retry must only downgrade the intended uncovered-parameter case to a lint. Auto-trait restrictions are explicitly soundness-motivated for dyn objects and generic blanket impls; changes there can invalidate object safety and auto-trait reasoning.

## Test/Build Signals

Build signals include successful query provider registration and stable inference-variable remapping in orphan diagnostics. Test signals should cover local trait acceptance, foreign trait/local type acceptance, no-local-input errors, uncovered type parameter lints and errors, projections and aliases in impl headers, auto-trait impls for local and nonlocal ADTs, trait-object auto-trait impl rejection, generic `T: ?Sized` auto-trait rejection, primitive/tuple/pointer foreign auto-trait rejection, and diagnostic spans on self type versus trait path.
