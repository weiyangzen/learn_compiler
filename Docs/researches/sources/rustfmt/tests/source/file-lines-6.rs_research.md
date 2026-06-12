# Research: sources/rustfmt/tests/source/file-lines-6.rs

## Purpose

This rustfmt source fixture declares in-file formatting directives: `rustfmt-file_lines: [{"file":"tests/source/file-lines-6.rs","range":[9,10]}]`.

## Important APIs and Data Structures

Visible Rust surfaces include functions: `bar`, `baz`; structs: `A`; modules: `foo`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture. The directory name and leading directives supply the option-specific scenario for this run.

## Dependencies

The fixture depends on rustfmt configuration parsing, Rust module syntax, comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, documentation comments, modules, method chains.

## Risks

Key risks are misinterpreting option-specific expected formatting; dropping, moving, or over-wrapping comments.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure. Leading directives: `rustfmt-file_lines: [{"file":"tests/source/file-lines-6.rs","range":[9,10]}]`
