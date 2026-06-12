# Research: sources/rustfmt/tests/source/extern.rs

## Purpose

This rustfmt source fixture declares in-file formatting directives: `rustfmt-normalize_comments: true`.

## Important APIs and Data Structures

Visible Rust surfaces include functions: `c_func`, `foo`, `bar`, `DMR_GetDevice`, `quux`, `syscall`, `freopen`; constants: `fn`; macros: `macro_rules!`, `x!`; attributes: `test123`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture. The directory name and leading directives supply the option-specific scenario for this run.

## Dependencies

The fixture depends on rustfmt configuration parsing, macro token-tree parsing, comment and doc-comment rewriting, unresolved crate paths used as syntax fixtures. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, macros, method chains, attributes, extern items, const/generic syntax.

## Risks

Key risks are misinterpreting option-specific expected formatting; dropping, moving, or over-wrapping comments; formatting opaque macro tokens as normal Rust.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure. Leading directives: `rustfmt-normalize_comments: true`
