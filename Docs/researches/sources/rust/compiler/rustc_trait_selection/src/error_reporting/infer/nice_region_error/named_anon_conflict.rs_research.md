# Research: sources/rust/compiler/rustc_trait_selection/src/error_reporting/infer/nice_region_error/named_anon_conflict.rs

## Purpose

This file reports explicit lifetime requirements when a named lifetime and an anonymous elided lifetime must be the same. The canonical user-facing situation is a function parameter like `y: &T` needing to carry the same named lifetime as another parameter or return type.

## Important APIs/data structures

- `NiceRegionError::try_report_named_anon_conflict` returns an un-emitted `Diag`.
- It uses `NiceRegionError::regions` to obtain the span, subregion, and superregion.
- It identifies named regions with `Region::is_named` and anonymous candidates with `tcx.is_suitable_region`.
- It calls `find_param_with_region` to find the affected parameter and synthesize a replacement type.
- It emits `ExplicitLifetimeRequired::{WithIdent, WithParamType}` depending on whether the parameter pattern has a simple identifier.

## Control flow

The function first checks both possible orientations: named subregion with anonymous superregion, or anonymous subregion with named superregion. Once it finds a named/anonymous pair, it rejects `'static` suggestions because adding `'static` to a parameter is usually misleading. It then extracts the anonymous parameter information and suitable-region metadata. The reporter rejects cases where the matched parameter region is not actually anonymous and skips impl items. It also suppresses a case where the anonymous lifetime belongs to the first method parameter and `find_anon_type` can identify it, allowing other diagnostics to handle `self` more appropriately. Finally it constructs a diagnostic using either the parameter identifier or the parameter type span.

## Dependencies

The file depends on `find_anon_type`, `find_param_with_region`, HIR parameter information, `ExplicitLifetimeRequired` diagnostics, and the shared `NiceRegionError` state. It uses tracing only for debug visibility.

## Integration points

`try_report_from_nll` in `mod.rs` calls this function first for NLL-compatible nice diagnostics. It also participates in the full `try_report` path before other nice diagnostics. Its output feeds the main region error pipeline via `infer/region.rs`, which emits the returned diagnostic if this reporter applies.

## Risks

The reporter intentionally avoids impl items and `'static`, so a valid but uncommon case may fall through to a less specific diagnostic. It depends on accurate detection of anonymous regions and on replacement type formatting from `find_param_with_region`; if region folding misses an occurrence, the suggestion can disappear. Span selection differs for identifier versus non-identifier parameter patterns, so destructuring parameters require careful UI coverage.

## Test/build signals

Tests should include simple named/elided parameter conflicts, destructured parameters, method receiver cases, impl item exclusions, and `'static` named lifetime cases. The key build signal is that `ExplicitLifetimeRequired` can still be constructed with the synthesized type and span fields provided here.
