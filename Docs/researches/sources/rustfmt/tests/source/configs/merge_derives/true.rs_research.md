# Research: sources/rustfmt/tests/source/configs/merge_derives/true.rs

## Purpose

This file is a rustfmt configuration fixture for combining consecutive derive attributes. The path encodes `merge_derives` with scenario `true`. In-file directives include `rustfmt-merge_derives: true`.

## Important APIs and Data Structures

Visible Rust surfaces include enums: `Foo`, `Bar`, `FooBar`; modules: `foo`, `bar`, `foobar`; attributes: `bar`, `derive(Eq, PartialEq)`, `foo`, `derive(Debug)`, `foobar`, `derive(Copy, Clone)`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture. The directory name and leading directives supply the option-specific scenario for this run.

## Dependencies

The fixture depends on rustfmt configuration parsing, Rust module syntax, comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, modules, method chains, attributes.

## Risks

Key risks are misinterpreting option-specific expected formatting; dropping, moving, or over-wrapping comments.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure. Leading directives: `rustfmt-merge_derives: true`
