# Research: sources/rust/src/tools/clippy/clippy_lints/src/functions/result.rs

## Purpose
This file implements `RESULT_UNIT_ERR` and `RESULT_LARGE_ERR` for functions, methods, trait items, and closures returning `Result`. It discourages public `Result<_, ()>` APIs and large error variants that inflate `Result` size.

## Important APIs/Data Structures
`result_err_ty` extracts the HIR return type span and typed `Err` type for function declarations whose output is diagnostic `Result`. Entry points are `check_item`, `check_impl_item`, `check_trait_item`, and `check_expr`. `check_result_unit_err` and `check_result_large_err` emit the two lint families.

## Control Flow
Function-like items are inspected if their return type is `Result`. Exported APIs are checked for unit error type, with no-std gating through `ERROR_IN_CORE`. All applicable functions are checked for large error types unless their ADT is in the configured ignore set. Enum errors get variant-specific labels via `AdtVariantInfo`; other types use approximate type size. Closures are separately analyzed by unpacking closure output binders and checking returned `Result` error types.

## Dependencies
The module depends on rustc type signatures, erased bound regions, diagnostic item lookup, Clippy `approx_ty_size`, `AdtVariantInfo`, MSRV utilities, no-std detection, and trait-impl detection.

## Integration Points
`functions/mod.rs` calls this from item, impl-item, trait-item, and expression hooks. Configuration supplies `large_error_threshold`, `large_error_ignored`, and `msrv`.

## Risks
Type size estimates are platform-dependent and approximate for non-local or complex types. Trait impl methods are skipped because signatures are constrained externally. Closure analysis depends on typed output shape and may miss inference-heavy cases.

## Test/Build Signals
Tests should cover exported/non-exported `Result<_, ()>`, no-std with MSRV before and after `Error` in core, large local enum variants, large non-enum types, ignored error ADTs, trait impl methods, trait declarations, and closures with explicit or inferred `Result` returns.
