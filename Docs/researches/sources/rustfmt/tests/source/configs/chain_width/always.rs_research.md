# Research: sources/rustfmt/tests/source/configs/chain_width/always.rs

## Purpose

This file is a rustfmt configuration fixture for line breaking for method and field access chains at different width limits. The path encodes `chain_width` with scenario `always`. In-file directives include `rustfmt-chain_width: 1`.

## Important APIs and Data Structures

Visible Rust surfaces include functions: `blorp`, `main`; structs: `Fluent`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture. The directory name and leading directives supply the option-specific scenario for this run.

## Dependencies

The fixture depends on rustfmt configuration parsing, comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, method chains.

## Risks

Key risks are misinterpreting option-specific expected formatting; dropping, moving, or over-wrapping comments.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure. Leading directives: `rustfmt-chain_width: 1`
