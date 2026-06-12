# Research: sources/rustfmt/tests/source/configs/brace_style/item_always_next_line.rs

## Purpose

This file is a rustfmt configuration fixture for placement of braces for functions and item-like constructs. The path encodes `brace_style` with scenario `item_always_next_line`. In-file directives include `rustfmt-brace_style: AlwaysNextLine`.

## Important APIs and Data Structures

Visible Rust surfaces include functions: `it_works`; structs: `Bar`, `Lorem`, `Dolor`; enums: `Foo`; modules: `tests`; attributes: `cfg(test)`, `test`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture. The directory name and leading directives supply the option-specific scenario for this run.

## Dependencies

The fixture depends on rustfmt configuration parsing, Rust module syntax, conditional compilation attributes, comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, modules, where clauses, attributes, cfg gates.

## Risks

Key risks are misinterpreting option-specific expected formatting; dropping, moving, or over-wrapping comments; changing cfg-gated item association.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure. Leading directives: `rustfmt-brace_style: AlwaysNextLine`
