# Research: sources/rust/compiler/rustc_middle/src/ty/normalize_erasing_regions.rs

## Purpose

`normalize_erasing_regions.rs` provides `TyCtxt` helpers for normalization in contexts that do not care about regions and are outside type inference. It erases/anonymizes regions before normalizing aliases, reducing query cache pollution and producing region-erased results for codegen-like consumers.

## Important APIs and Data Structures

- `NormalizationError<'tcx>` distinguishes failed normalization of a `Type` or a `Const`.
- `TyCtxt::normalize_erasing_regions` erases regions and normalizes, assuming success.
- `TyCtxt::try_normalize_erasing_regions` is the fallible variant.
- `assert_fully_normalized` and `debug_assert_fully_normalized` verify that a value is unchanged by normalization after erasure.
- `normalize_erasing_late_bound_regions` erases late-bound regions before normalizing.
- `instantiate_and_normalize_erasing_regions` and `try_instantiate_and_normalize_erasing_regions` instantiate an `EarlyBinder` and then normalize.
- `NormalizeAfterErasingRegionsFolder` and `TryNormalizeAfterErasingRegionsFolder` drive recursive normalization of types and consts.

## Control Flow

Each public normalization method first calls `skip_normalization` where applicable, erases and anonymizes regions, and returns early if the value has no aliases. Otherwise, it folds the value. The infallible folder calls `try_normalize_generic_arg_after_erasing_regions` and bugs if normalization fails, directing callers to the fallible API. The fallible folder converts query `NoSolution` results into `NormalizationError::Type` or `NormalizationError::Const` while continuing to use the same cached generic-argument normalization query.

Instantiation helpers first substitute generic arguments into an `EarlyBinder`, then pass the instantiated value through the same region-erasing normalization path. Late-bound region normalization erases binder regions via `instantiate_bound_regions_with_erased` before normalizing.

## Dependencies

The file depends on `TyCtxt`, `TypingEnv`, `EarlyBinder`, `GenericArgsRef`, `Unnormalized`, `TypeFoldable`, `TypeFolder`, `FallibleTypeFolder`, alias-detection via `TypeVisitableExt`, and the `try_normalize_generic_arg_after_erasing_regions` query.

## Integration Points

These helpers are used by instance type computation, MIR instantiation, layout code, inhabitedness evaluation of generic predicates, and other post-analysis consumers that need normalized, region-erased types or consts. `NormalizationError` is also referenced by layout and instance code to distinguish normalization failure from other layout or resolution errors.

## Risks

Using the infallible API where normalization can fail causes a compiler bug instead of a recoverable diagnostic. Erasing regions too late would pollute query keys; erasing them too early in an inference-sensitive context would lose required information. The pseudo-canonical query input must match the `TypingEnv`, or normalization can observe the wrong opaque reveal or trait-solving mode.

## Test and Build Signals

Signals include tests for associated type normalization after monomorphization, normalization failure diagnostics in layout-sensitive code, late-bound region erasure in function signatures, opaque reveal mode transitions, and debug assertions that already-normalized values remain unchanged. Query-cache behavior should remain stable in perf-sensitive codegen paths.
