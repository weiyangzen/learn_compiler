# Research: sources/rust-clippy/clippy_lints/src/items_after_test_module.rs

## Purpose
`items_after_test_module.rs` implements `ITEMS_AFTER_TEST_MODULE`. It reports non-test items declared after a `#[cfg(test)]` module, encouraging test modules to appear at the end of a module.

## Important APIs/data structures
`cfg_test_module` identifies module items with cfg(test), non-expanded spans, and no proc-macro origin. The pass uses module item order, HIR owner ids, and multipart suggestions.

## Control flow
`check_mod` finds the first cfg-test module in a module's item list. It collects subsequent items, excluding the generated test harness `main`. If the trailing items are all non-module, non-expanded, non-proc-macro items and the lint is not allowed on them, it emits a diagnostic spanning the test module and later item definitions. When there is a preceding item and source text is available, it suggests moving the after-items before the test module and deleting their old location.

## Dependencies
The lint depends on cfg-test detection, proc-macro detection, rustc expansion metadata for the test harness, source text extraction, `fulfill_or_allowed`, and diagnostic suggestion styles.

## Integration points
`lib.rs` registers it as a late pass near other source-organization lints. It works per module and does not reorder nested modules after a test module.

## Risks
The machine-applicable movement is only offered in a constrained case; comments, attributes, and modules after tests may prevent suggestions. It only considers the first cfg-test module.

## Test/build signals
Tests should cover items after tests, no items after tests, generated test harness main, proc-macro and macro-expanded items, trailing modules, allow/expect attributes, and suggestion text. Build risks include expansion metadata and module item APIs.
