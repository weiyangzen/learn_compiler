# Research: sources/rustfmt/tests/source/imports/imports-reorder-lines.rs

## Purpose

This rustfmt fixture targets import formatting, ordering, grouping, comments, aliases, and raw identifiers across comments, imports, modules.

## Important APIs and Data Structures

Visible Rust surfaces include modules: `test`; imports: `std::str`, `std::cmp::{d, c, b, a}`, `std::cmp::{b, e, g, f}`, `std::ddd::aaa`, `std::ddd`, `std::ddd::bbb`, and 7 more.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture.

## Dependencies

The fixture depends on Rust use-tree syntax, Rust module syntax, comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, imports, modules.

## Risks

Key risks are dropping, moving, or over-wrapping comments; changing import grouping or comment ownership.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure.
