# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/tests.rs

## Purpose

This file is the shared test harness for the `ide-assists` crate. It defines standard test configurations, helper functions for checking assist applicability and output, generated-doctest support, and crate-level integration tests for ordering, filtering, and resolve strategies.

## Important APIs/Data Structures

- `TEST_CONFIG`, `TEST_CONFIG_NO_GROUPING`, `TEST_CONFIG_NO_SNIPPET_CAP`, and `TEST_CONFIG_IMPORT_ONE` provide common `AssistConfig` variants.
- `assists(db, config, resolve, range)` wraps `crate::assists` with HIR database attachment and downcaster registration for tests.
- `with_single_file` creates a one-file fixture database.
- `check_assist`, `check_assist_with_config`, `check_assist_no_snippet_cap`, `check_assist_import_one`, and label/not-applicable variants are the main helpers used by handler tests.
- `check_doc_test` executes documentation examples generated into `tests/generated.rs`.
- `ExpectedResult` models harness expectations: not applicable, unresolved, transformed output, target text, or label.
- `check_with_config` is the core helper that builds context, invokes a single handler, resolves source changes, applies text edits and snippet edits, and compares output.

## Control Flow

Focused handler tests call one of the `check_assist*` helpers. Those helpers normalize expected fixture indentation, construct a `RootDatabase` from cursor or range markers, create an `AssistContext`, run exactly one handler into an `Assists` accumulator, choose an assist by label or priority, and validate the expected result. For `After` checks, it applies all source edits, snippet edits, and file-system edits to produce comparable output.

Generated doctests use `check_doc_test`, which runs the full public assist registry with `AssistResolveStrategy::All`, finds the requested assist ID, applies the resulting edit, and compares the transformed text. The lower half of the file contains integration tests that validate assist priority for field structs and `if` expressions, allowed-kind filtering, and lazy versus eager source-change resolution.

## Dependencies

The harness depends on `expect-test`, `hir` database traits and tracing setup, `ide_db` fixtures and assist types, `test_fixture::WithFixture`, `test_utils::extract_offset`, `stdx::trim_indent`, and `syntax::TextRange`. It imports the local crate's assist types, config, context, accumulator, and handler signature.

## Integration Points

Every handler file with in-file tests imports helpers from this module. The generated test module is declared as `mod generated;`, and `tests/generated.rs` imports `check_doc_test` from here. The handlers in this work item use `check_assist`, `check_assist_by_label`, `check_assist_not_applicable`, and `check_assist_not_applicable_by_label`. The public `crate::assists` integration path is also exercised here, so `lib.rs` registration errors are visible through doctests and ordering/filtering tests.

## Risks

The harness picks the first assist by priority when no label is specified, so unrelated handler ordering changes can break tests that do not use label-specific helpers. Fixture indentation normalization can hide or introduce whitespace differences if expected strings are not shaped carefully. Snippet-capable and non-snippet-capable behavior must be tested with the right config or placeholders may appear unexpectedly. `check_doc_test` finds assists by ID from the full registry, so duplicate IDs or unavailable minicore fixture dependencies can cause confusing failures.

## Test/Build Signals

This file is itself a test target. Strong signals include the integration tests `assist_order_field_struct`, `assist_order_if_expr`, `assist_filter_works`, and `various_resolve_strategies`. Handler-specific tests in the files from this work item depend on these helpers. Useful validation commands are `cargo test -p ide-assists assist_order`, `cargo test -p ide-assists assist_filter_works`, `cargo test -p ide-assists various_resolve_strategies`, and `cargo test -p ide-assists` for the complete harness and generated doctests.
