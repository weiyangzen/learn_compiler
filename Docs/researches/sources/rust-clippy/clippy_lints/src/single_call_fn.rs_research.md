# Research: sources/rust-clippy/clippy_lints/src/single_call_fn.rs

## Purpose
Implements the `SINGLE_CALL_FN` restriction lint. It reports local functions or associated functions that are referenced exactly once, excluding tests and functions that should be preserved for API or macro reasons.

## Important APIs/Data Structures
`SingleCallFn` holds `avoid_breaking_exported_api` from `Conf` and `def_id_to_usage: FxIndexMap<LocalDefId, CallState>`. `CallState` is either `Once { call_site: Span }` or `Multiple`. `is_valid_item_kind` filters to normal item, impl item, or trait item functions.

## Control Flow
`check_expr` observes path expressions that resolve to local `DefKind::Fn` or `DefKind::AssocFn`. The first reference inserts `Once`; a second reference upgrades the state to `Multiple`. `check_crate_post` walks the collected map after all expressions are visited and emits on entries still marked `Once` unless `is_function_allowed` filters the function out.

## Dependencies
The lint depends on HIR resolution, `DefKind`, `LocalDefId`, effective visibility data, Clippy proc-macro detection, and `is_in_test_function`. Diagnostics use `span_lint_hir_and_then` so the main span is the function body/signature and the call site is attached as a note.

## Integration Points
It integrates with Clippy configuration through `avoid_breaking_exported_api`. It also respects test detection and proc macro origins so generated or test-only functions are not reported.

## Risks
The lint counts path references, not semantic call graph cost or readability value. Passing a function as a value still counts as one use. The restriction category makes false positives expected in code that intentionally names small helpers for structure, generic factoring, or documentation.

## Test/Build Signals
No inline tests are present. Build signals are Clippy pass registration and successful compilation against rustc HIR APIs. UI tests should cover public API filtering, proc macro filtering, test exclusion, and path references that are not direct calls.
