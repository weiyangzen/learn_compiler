# Research: sources/rustfmt/tests/source/imports/imports_granularity_crate.rs

## Purpose

This rustfmt source fixture declares in-file formatting directives: `rustfmt-imports_granularity: Crate`.

## Important APIs and Data Structures

Visible Rust surfaces include imports: `a::{c,d,b}`, `a::{d, e, b, a, f}`, `a::{f, g, c}`, `a::b`, `a::c`, `a::d`, and 30 more; attributes: `doc(hidden)`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture. The directory name and leading directives supply the option-specific scenario for this run.

## Dependencies

The fixture depends on rustfmt configuration parsing, Rust use-tree syntax, comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, imports, method chains, attributes.

## Risks

Key risks are misinterpreting option-specific expected formatting; dropping, moving, or over-wrapping comments; changing import grouping or comment ownership.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure. Leading directives: `rustfmt-imports_granularity: Crate`
