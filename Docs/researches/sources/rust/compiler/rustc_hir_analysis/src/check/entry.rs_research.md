# Research: sources/rust/compiler/rustc_hir_analysis/src/check/entry.rs

## Purpose

`entry.rs` validates the crate entry function, specifically a discovered Rust `main`, against the language rules for main functions. It rejects async main, `#[track_caller]`, unsupported `#[target_feature]`, generics, where clauses, and invalid signatures or return types.

## Important APIs and Data Structures

- Public entry: `check_for_entry_fn(tcx) -> Result<(), ErrorGuaranteed>`.
- Core checker: `check_main_fn_ty(tcx, main_def_id)`.
- Diagnostic span helpers locate the local function item, generic parameter span, where-clause span, asyncness span, and return type span.
- The checker uses `tcx.entry_fn(())`, `EntryFnType::Main`, `tcx.fn_sig`, `tcx.asyncness`, `tcx.codegen_fn_attrs`, `tcx.lang_items().termination()`, and the shared `check_function_signature`.

## Control Flow

`check_for_entry_fn` only acts when the crate entry is a `Main` entry. `check_main_fn_ty` obtains the main signature and local diagnostic def-id, rejects disallowed attributes or asyncness, then computes the expected return type. If the `Termination` lang item exists, it normalizes the declared return type and proves it implements `Termination`; otherwise, it expects `()`.

After the return type is known, the file constructs an empty-argument safe Rust ABI signature and delegates exact signature comparison to `check_function_signature`. It then separately checks for generic parameters, late-bound variables, and where predicates to emit tailored main-specific diagnostics.

## Dependencies

The file depends on HIR node lookup, attribute lookup through `find_attr!`, type context signature queries, inference and obligation contexts, region resolution, trait selection fulfillment, lang items, codegen function attributes, target properties, and error types from `crate::errors`. It imports the shared parent helper `check_function_signature`.

## Integration Points

This checker is part of the `rustc_hir_analysis::check` phase and validates the entry function after `tcx.entry_fn` has identified it. It integrates with the `Termination` trait lang item, target feature gating for non-wasm targets, rustdoc behavior, and common function-signature diagnostics. Its output influences whether the crate can proceed past HIR analysis for executable entry validation.

## Risks

The function uses an empty parameter environment because `main` should not have where clauses or generics; if this assumption changes, return-type normalization and obligation proving would need adjustment. Extern or non-local entry def-ids fall back to `CRATE_DEF_ID` for diagnostics, so span quality can vary. The `Termination` lang item path must reject bound-variable return types before registering obligations, or generic return types could produce confusing errors. Target-feature handling has a wasm exception and a rustdoc exception that must stay aligned with codegen rules.

## Test and Build Signals

Relevant tests include UI coverage for async main, generic main, where clauses on main, invalid parameter lists, invalid return types, custom `Termination` implementations, `#[track_caller]`, and target-feature-on-main behavior. Build signals are successful compilation of `rustc_hir_analysis` and no regressions in entry function query behavior for bins, tests, rustdoc, and wasm targets.
