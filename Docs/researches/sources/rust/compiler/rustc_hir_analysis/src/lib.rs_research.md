# Research: sources/rust/compiler/rustc_hir_analysis/src/lib.rs

## Purpose

This is the crate root for `rustc_hir_analysis`, the compiler crate responsible for type analysis over HIR. It documents the major type-checking phases, declares modules, registers query providers, runs crate-level type checking, validates C-variadic ABI usage, and exposes rustdoc/Clippy-oriented lowering helpers.

## Important APIs and Data Structures

- `provide(providers)` installs query providers from collect, coherence, check, outlives, variance, delegation, impl WF, unused-trait, and diagnostic HIR WF modules.
- `check_crate(tcx)` is the main crate analysis driver.
- `check_c_variadic_abi` validates whether a C-variadic function declaration uses a supported or feature-gated ABI.
- `lower_ty(tcx, hir_ty)` and `lower_const_arg_for_rustdoc(tcx, hir_ct, ty)` expose limited HIR lowering outside normal body type checking.
- Public modules include `check`, `autoderef`, `errors`, `hir_ty_lowering`, and `hir_wf_check`; several implementation modules remain private.

## Control Flow

`provide` first lets submodules register their providers, then fills specific provider slots such as `diagnostic_hir_wf_check`, inferred outlives queries, delegation signature inheritance, impl parameter constraint enforcement, and variance queries.

`check_crate` times the type-checking run, performs coherence-related checks and item WF checks, then visits HIR body owners in parallel. It evaluates static initializers and eligible consts, type-checks non-child and non-anon-const bodies, ensures coroutine-by-move body IDs when needed, optionally dumps rustc-internal attribute data, and finally checks unused traits.

The public lowering helpers find the enclosing item-like environment and create a `collect::ItemCtxt` lowerer. `lower_ty` is marked quasi-deprecated because body contexts with inference can ICE if lowered outside the normal type-checking pipeline.

## Dependencies

The crate root depends on `rustc_middle::query::Providers`, `rustc_middle::ty`, HIR definitions, ABI support from `rustc_abi`, diagnostics and feature gates from `rustc_session`, trait selection, and all local analysis modules.

## Integration Points

This file is the connection point between `rustc_middle` queries and the implementation modules in this crate. Driver code calls `provide` to populate providers and `check_crate` to run HIR analysis. Rustdoc and Clippy use the exposed lowering functions and public modules.

## Risks

Provider registration order and names must remain synchronized with `rustc_middle` query definitions. `check_crate` deliberately triggers queries for side effects; missing one can suppress diagnostics or allow bad crates through. The rustdoc lowering helpers bypass normal body inference, so expanding their use can reintroduce ICEs. Feature-gated dump paths only run under `rustc_attrs` and rely on diagnostic side effects.

## Test and Build Signals

Build signals include successful query provider linkage and full compiler crate build. Runtime/UI signals include coherence diagnostics, static/const evaluation errors, unused trait reports, rustc internal dump attributes, ABI feature-gate diagnostics, and rustdoc/Clippy tests that call `lower_ty` or `lower_const_arg_for_rustdoc`.
