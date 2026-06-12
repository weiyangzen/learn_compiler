# Research: sources/rustfmt/tests/source/configs/doc_comment_code_block_width/100_greater_max_width.rs

## Purpose

This file is a rustfmt configuration fixture for wrapping and formatting fenced Rust code in doc comments. The path encodes `doc_comment_code_block_width` with scenario `100_greater_max_width`. In-file directives include `rustfmt-max_width: 50`, `rustfmt-format_code_in_doc_comments: true`, `rustfmt-doc_comment_code_block_width: 100`.

## Important APIs and Data Structures

Visible Rust surfaces include functions: `from_bytes`; constants: `fn`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture. The directory name and leading directives supply the option-specific scenario for this run.

## Dependencies

The fixture depends on rustfmt configuration parsing, comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, documentation comments, method chains, const/generic syntax.

## Risks

Key risks are misinterpreting option-specific expected formatting; dropping, moving, or over-wrapping comments.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure. Leading directives: `rustfmt-max_width: 50` `rustfmt-format_code_in_doc_comments: true` `rustfmt-doc_comment_code_block_width: 100`
