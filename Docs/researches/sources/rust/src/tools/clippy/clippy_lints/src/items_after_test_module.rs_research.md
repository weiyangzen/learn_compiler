# Research: sources/rust/src/tools/clippy/clippy_lints/src/items_after_test_module.rs

## Purpose
This file implements `ITEMS_AFTER_TEST_MODULE`, a style lint that reports non-test items declared after a `#[cfg(test)]` module. It encourages keeping test modules at the end of a module so production items remain visible and are less likely to be missed by tests.

## Important APIs/Data Structures
The pass is `ItemsAfterTestModule`, a `LateLintPass`. `cfg_test_module` identifies inline modules whose item span ends at the module inner span, have `cfg(test)`, and are not expanded/proc-macro generated. Diagnostics use `span_lint_hir_and_then` with optional multipart suggestions. `SpanRangeExt` extracts source text for moving items.

## Control Flow
`check_mod` iterates module items until it finds the first qualifying test module. It then collects later items, excluding the generated test harness `main`. It only lints if all later items are non-modules, non-expansion items, and non-proc-macro items, and if the lint has not been allowed on all candidate HIR ids. When a previous item exists and the source can be read, it suggests moving the trailing item text before the test module.

## Dependencies
The lint depends on `is_cfg_test`, `is_from_proc_macro`, `fulfill_or_allowed`, HIR module/item metadata, span extraction, and rustc expansion metadata for the test harness.

## Integration Points
`lib.rs` declares `mod items_after_test_module;` and registers `ItemsAfterTestModule` as a late pass. It integrates with lint-level filtering across multiple affected HIR ids through `fulfill_or_allowed`.

## Risks
The multipart suggestion is source-sensitive and only emitted when the trailing source span can be recovered. The lint avoids modules after test modules, macro-generated items, and proc-macro items to reduce rewrite risk. Multiple test modules are not deeply analyzed after the first qualifying one.

## Test/Build Signals
Tests should cover basic trailing functions, generated test harness `main`, allowed attributes on moved items, macro/proc-macro avoidance, modules after tests, and suggestion applicability. Build signals are correct access to `AstPass::TestHarness` and span APIs.
