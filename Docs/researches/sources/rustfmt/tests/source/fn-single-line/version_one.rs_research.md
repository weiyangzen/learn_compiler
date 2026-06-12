# Research: sources/rustfmt/tests/source/fn-single-line/version_one.rs

## Purpose

This rustfmt source fixture declares in-file formatting directives: `rustfmt-fn_single_line: true`, `rustfmt-style_edition: 2015`.

## Important APIs and Data Structures

Visible Rust surfaces include functions: `foo_expr`, `foo_stmt`, `foo_decl_local`, `foo_decl_item`, `empty`, `foo_return`, `foo_where`, `fooblock`, and 9 more; traits: `CoolTypes`, `CoolerTypes`; macros: `vec!`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture. The directory name and leading directives supply the option-specific scenario for this run.

## Dependencies

The fixture depends on rustfmt configuration parsing, comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, method chains, match arms, where clauses.

## Risks

Key risks are misinterpreting option-specific expected formatting; dropping, moving, or over-wrapping comments.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure. Leading directives: `rustfmt-fn_single_line: true` `rustfmt-style_edition: 2015`
