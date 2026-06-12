# Research: sources/rustfmt/tests/source/comment.rs

## Purpose

This rustfmt source fixture declares in-file formatting directives: `rustfmt-normalize_comments: true`, `rustfmt-wrap_comments: true`.

## Important APIs and Data Structures

Visible Rust surfaces include functions: `test`, `doc_comment`, `chains`, `issue_1086`, `main`, `some_fn`, `some_fn1`, `some_fn2`, and 2 more; enums: `Foo`; constants: `EXCEPTION_PATHS`; macros: `alone!`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture. The directory name and leading directives supply the option-specific scenario for this run.

## Dependencies

The fixture depends on rustfmt configuration parsing, comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, documentation comments, closures, method chains, const/generic syntax.

## Risks

Key risks are misinterpreting option-specific expected formatting; dropping, moving, or over-wrapping comments.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure. Leading directives: `rustfmt-normalize_comments: true` `rustfmt-wrap_comments: true`
