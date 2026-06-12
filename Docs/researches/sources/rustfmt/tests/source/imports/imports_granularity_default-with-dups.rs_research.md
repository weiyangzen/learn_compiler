# Research: sources/rustfmt/tests/source/imports/imports_granularity_default-with-dups.rs

## Purpose

This rustfmt fixture targets import formatting, ordering, grouping, comments, aliases, and raw identifiers across imports.

## Important APIs and Data Structures

Visible Rust surfaces include imports: `crate::lexer`, `crate::lexer::tokens::TokenData`, `crate::lexer::{tokens::TokenData}`, `crate::lexer::self`, `crate::lexer::{self}`, `crate::lexer::{self, tokens::TokenData}`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture.

## Dependencies

The fixture depends on Rust use-tree syntax. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for imports.

## Risks

Key risks are changing import grouping or comment ownership.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure.
