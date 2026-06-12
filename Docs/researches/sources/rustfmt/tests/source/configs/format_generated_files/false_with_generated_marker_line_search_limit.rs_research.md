# Research: sources/rustfmt/tests/source/configs/format_generated_files/false_with_generated_marker_line_search_limit.rs

## Purpose

This file is a rustfmt configuration fixture for whether generated files are skipped or formatted. The path encodes `format_generated_files` with scenario `false_with_generated_marker_line_search_limit`. In-file directives include `rustfmt-format_generated_files: false`, `rustfmt-generated_marker_line_search_limit: 15`, `@generated`.

## Important APIs and Data Structures

Visible Rust surfaces include functions: `main`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture. The directory name and leading directives supply the option-specific scenario for this run. Some expected paths intentionally preserve unchanged whitespace as the test signal.

## Dependencies

The fixture depends on rustfmt configuration parsing, comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments.

## Risks

Key risks are misinterpreting option-specific expected formatting; dropping, moving, or over-wrapping comments.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure. Leading directives: `rustfmt-format_generated_files: false` `rustfmt-generated_marker_line_search_limit: 15` `@generated`
