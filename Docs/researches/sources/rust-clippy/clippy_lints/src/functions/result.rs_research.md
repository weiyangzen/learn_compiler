# Research: sources/rust-clippy/clippy_lints/src/functions/result.rs

## Purpose

`result.rs` implements function-result lints for `Result<_, ()>` in exported APIs and large `Err` variants that make `Result` expensive to move.

## Important APIs/Data Structures

Important helpers are `result_err_ty`, `check_item`, `check_impl_item`, `check_trait_item`, `check_result_unit_err`, `check_result_large_err`, and `check_expr` for closures. It uses `large_error_threshold`, `large_error_ignored`, and MSRV for `Error` availability in `core`.

## Control Flow

`result_err_ty` extracts the HIR return type and typed error type from functions returning diagnostic `Result`. Item, impl-item, and trait-item checks run unit-error diagnostics for exported functions and large-error diagnostics for all matching functions except trait impl methods. Closure expressions are handled separately by inspecting closure output types. Large local enum errors get variant-specific labels; other types use approximate type size.

## Dependencies

Dependencies include HIR signatures and closures, rustc type information, effective visibility, trait method detection, no-std detection, MSRV utilities, `approx_ty_size`, `AdtVariantInfo`, and configured ignored error type IDs.

## Integration Points

This module is dispatched by `functions/mod.rs` from item, impl item, trait item, and expression hooks. It centralizes all `Result` return-type function lints.

## Risks

Large-type checks are platform-dependent and approximate for non-local types. Unit-error checks depend on API visibility and `std::error::Error` availability in no-std/core contexts. Trait impl methods are skipped because callers often cannot change the signature.

## Test/Build Signals

Tests should cover public/private functions, inherent methods, trait items, trait impl exclusions, closures, local enum variants over threshold, ignored types, no-std MSRV behavior, type aliases if supported by typed return extraction, and threshold configuration.
