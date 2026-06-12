# Research: sources/rustfmt/tests/source/issue-2520.rs

## Purpose

This rustfmt source fixture declares in-file formatting directives: `rustfmt-normalize_comments: true`, `rustfmt-format_code_in_doc_comments: true`.

## Important APIs and Data Structures

The file intentionally exposes little reusable API; its important data is the syntax itself: comments, whitespace, tokens, literals, and item boundaries consumed by rustfmt.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture. The directory name and leading directives supply the option-specific scenario for this run.

## Dependencies

The fixture depends on rustfmt configuration parsing, comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, documentation comments, regression coverage.

## Risks

Key risks are regressing the historical issue captured by the filename; misinterpreting option-specific expected formatting; dropping, moving, or over-wrapping comments.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure. Leading directives: `rustfmt-normalize_comments: true` `rustfmt-format_code_in_doc_comments: true`
