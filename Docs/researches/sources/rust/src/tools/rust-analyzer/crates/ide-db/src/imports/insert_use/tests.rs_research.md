# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/imports/insert_use/tests.rs

## Purpose
This file is the focused regression and behavior test suite for syntactic import insertion and merge behavior. It validates `insert_use.rs` and selected `merge_imports.rs` operations across formatting, grouping, cfg, visibility, aliasing, and shorthand edge cases.

## Important APIs/data structures
The tests use `check_with_config`, `check`, `check_crate`, `check_module`, `check_none`, `check_one`, `check_merge_only_fail`, `check_guess`, and `check_merge` as helper APIs. These helpers build `RootDatabase` fixtures, derive an `ImportScope`, parse a `use` path, run `insert_use_with_editor` or `try_merge_imports`, and compare text with `assert_eq_text`. The central configuration type under test is `InsertUseConfig`.

## Control flow
Individual tests provide before/after Rust fixtures and a target import path. Fixtures with `$0` select the insertion position; otherwise the entire source file is the scope. The helper parses the fixture into a database, creates a `Semantics` and `SyntaxEditor`, finds the insertion scope, applies the import insertion, finishes the edit, and compares the resulting root text. Merge-only tests parse two standalone use items and assert the merged result or failure.

## Dependencies
The test module depends on `test_fixture::WithFixture`, `test_utils`, `stdx::trim_indent`, the parent module, HIR prefix kinds, syntax parsing, and merge helpers.

## Integration points
These tests provide the main safety net for consumers of auto-import and import assists. They encode the expected public behavior of insertion APIs rather than implementation internals.

## Risks
The suite is text-fragile by design: small formatting changes require many expected-output updates. Some tests document suboptimal behavior, such as `split_out_merge`, so passing tests does not always mean ideal formatting. Coverage is broad but centered on syntactic fixtures, not full semantic import search.

## Test/build signals
Coverage markers assert that key insertion branches execute. Scenarios include cfg attributes in signatures/bodies, empty scopes, comments and shebangs, grouping order, crate/module/one/item granularity, globs, renamed imports, visibility/attribute-sensitive merging, granularity guessing, and regressions for missing semicolons and cfg modules.
