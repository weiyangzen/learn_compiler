# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/tests.rs

## Purpose

`tests.rs` is the central test harness for `ide-completion`. It declares completion test submodules, defines a common fixture and `TEST_CONFIG`, builds analysis databases from annotated fixtures, renders deterministic completion lists, and applies completion edits for edit-based assertions.

## Important APIs/Data Structures

- `BASE_ITEMS_FIXTURE` provides common Rust items for location-oriented tests.
- `TEST_CONFIG` enables the default test completion behavior, including snippets, imports, term search, callable argument filling, and insert-use configuration.
- `completion_list*`, `check*`, and `check_edit*` are assertion helpers.
- `position` parses multi-file fixtures into `RootDatabase` and `FilePosition`.
- `get_all_items` invokes `crate::completions` and validates source ranges.
- `render_completion_list` converts `CompletionItem`s into stable expectation text.

## Control Flow

Most tests call `check`, `check_no_kw`, or `check_edit`. These helpers build a database from a fixture, invoke completions under `TEST_CONFIG`, filter/sort/render items, and compare against `expect_test` output. `check_edit` finds a completion by lookup text, unions its primary edit with resolved import edits from `resolve_completion_edits`, applies the combined edit to the file text, and compares the result.

## Dependencies

The harness depends on `RootDatabase`, HIR downcasting and tracing setup, fixture parsing via `ChangeFixture`, `expect_test`, insert-use configuration, completion config/types, `resolve_completion_edits`, and `assert_eq_text`.

## Integration Points

All listed attribute tests and many renderer/completion module tests import helpers from this file. It is the stable interface for asserting both display lists and concrete completion edits across the crate.

## Risks

- Sorting and rendering choices define golden-test output; changing them can churn many expectations.
- `TEST_CONFIG` is broad and feature-rich, so tests may implicitly depend on snippets/imports/term-search being enabled.
- `check_edit` expects exactly one completion matching lookup text and panics otherwise.
- Source range validation catches invalid completions but can make unrelated test failures surface through harness assertions.

## Test/Build Signals

The file includes smoke/regression tests for no completions in `for` keyword positions, macro-rule completion inside macro input, and no completions in comments/doc comments. Its helpers are the main test/build signal for the entire `ide-completion` crate.
