# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/context/tests.rs

## Purpose

This file is a focused test suite for completion context expected-type and expected-name inference. It builds small Rust fixtures with a `$0` cursor marker, constructs a `CompletionContext`, and asserts the inferred `expected_type` and `expected_name` strings. It does not directly test the full completion item list; it validates the context data that downstream completion ranking and rendering consume.

## Important APIs and Data Structures

- `check_expected_type_and_name` is the central helper. It parses a rust-analyzer fixture with `position`, creates `CompletionContext::new`, formats the optional expected type with `HirDisplay::display_test`, formats the optional expected name, and compares the result with `expect_test::Expect`.
- `TEST_CONFIG` supplies the standard completion configuration used by the broader crate tests.
- `position` turns an inline fixture into a database and cursor position.
- `hir::attach_db` is used around `CompletionContext::new` and type display, keeping HIR access tied to the test database.
- `expect!` snapshots encode the asserted `ty: ..., name: ...` values.
- `cov_mark::check!` calls verify that specific `analysis.rs` coverage markers were hit for important expected-type branches.

## Control Flow

Each test passes one or more fixtures to `check_expected_type_and_name`. The helper constructs the test database and cursor, creates a completion context, reads `completion_context.expected_type` and `completion_context.expected_name`, normalizes missing values to `?`, and asserts a single line.

The tested scenarios progress through many syntactic positions: let initializers and let patterns, function call arguments, reference and mutable-reference arguments, dereference arguments, record expression fields, match arm patterns and bodies, tuple struct patterns, if-let and if conditions/bodies, function returns, closure returns, generic functions and methods, record functional update, function parameter patterns, field access under reference prefixes, assignment and dereference assignment, return expressions, break expressions in loops/labeled loops/labeled blocks, and logical operators.

## Dependencies

The file depends on `expect_test` for snapshot assertions, `hir::HirDisplay` for stable test rendering of expected types, and internal test utilities from `crate::tests`. Its core dependency is `crate::context::CompletionContext`, which means the tests exercise the analysis path indirectly through the real context constructor rather than isolated helper calls.

## Integration Points

These tests are the direct safety net for `context/analysis.rs` expected-type behavior. The `cov_mark::check!` calls connect specific fixtures to branches in `expected_type_and_name`, ensuring changes do not silently bypass intended code paths. The expected type/name data validated here feeds completion relevance in `item.rs` and completion production in `lib.rs`, because exact name and type matches affect which completions are presented as more relevant.

## Risks

The suite is broad for expected type inference but intentionally narrow in scope. It does not assert full completion lists, macro expansion behavior, qualifier context, attribute contexts, or path-kind classification. Some expectations document known gaps, such as a bare function parameter pattern with `$0: Foo` returning unknown due to parser recovery around `:`. Snapshot strings depend on HIR display formatting and may need updates if display conventions change without semantic behavior changing.

## Test and Build Signals

The primary signal is the expected output line for each fixture. Passing tests indicate that `CompletionContext::new` can compute expected types and names for common incomplete-code positions. Coverage checks confirm that key branches in `analysis.rs` remain exercised. Build success also confirms that fixture parsing, HIR attachment, and test display APIs remain compatible with the completion context implementation.
