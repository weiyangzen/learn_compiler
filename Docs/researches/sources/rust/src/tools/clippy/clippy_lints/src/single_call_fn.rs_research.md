# Research: sources/rust/src/tools/clippy/clippy_lints/src/single_call_fn.rs

## Purpose

Implements the restriction `SINGLE_CALL_FN` lint, which reports local functions or associated functions that are referenced exactly once.

## Important APIs/Data Structures

`SingleCallFn` stores `avoid_breaking_exported_api` from configuration and an `FxIndexMap<LocalDefId, CallState>`. `CallState` records either one call-site span or `Multiple`. `is_valid_item_kind` filters to item, impl item, and trait item definitions.

## Control Flow

`check_expr` records each path expression that resolves to a local `Fn` or `AssocFn`. The first use stores a `Once` state and the second switches to `Multiple`. `check_crate_post` iterates final usage states and lints remaining one-call functions unless they are exported, macro-generated, test-owned, proc-macro generated, or otherwise unsupported.

## Dependencies

Uses rustc HIR resolution, local def ids, effective visibility, `DefKind`, `is_in_test_function`, and Clippy proc-macro detection. Diagnostics use `span_lint_hir_and_then` so the function definition is primary and the single call site is noted.

## Integration Points

The pass is crate-global because usage counts are only complete at `check_crate_post`. Configuration comes from `Conf::avoid_breaking_exported_api`, which keeps public API compatibility behavior aligned with other Clippy lints.

## Risks

This is intentionally noisy as a restriction lint. It counts path references rather than semantically distinguishing calls from passing function items, so refactors may need allows. Macro and test filtering reduces unstable diagnostics but can hide real one-use helpers.

## Test/Build Signals

Test coverage should include free functions, impl methods, trait items, exported items under `avoid_breaking_exported_api`, tests, proc macros, extern functions, one use versus two uses, and a noted call-site span. Build signals center on HIR node and visibility API changes.
