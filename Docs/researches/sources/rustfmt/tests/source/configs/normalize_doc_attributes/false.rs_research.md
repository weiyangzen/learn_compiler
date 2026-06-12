# Research: sources/rustfmt/tests/source/configs/normalize_doc_attributes/false.rs

## Purpose

This file is a rustfmt configuration fixture for conversion between doc attributes and doc comments. The path encodes `normalize_doc_attributes` with scenario `false`. In-file directives include `rustfmt-normalize_doc_attributes: false`.

## Important APIs and Data Structures

Visible Rust surfaces include enums: `Foo`, `Bar`; modules: `FooBar`; attributes: `doc = " Example item documentation"`, `doc = " Lots of space"`, `doc = "no leading space"`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture. The directory name and leading directives supply the option-specific scenario for this run.

## Dependencies

The fixture depends on rustfmt configuration parsing, Rust module syntax, comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, modules, attributes.

## Risks

Key risks are misinterpreting option-specific expected formatting; dropping, moving, or over-wrapping comments.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure. Leading directives: `rustfmt-normalize_doc_attributes: false`
