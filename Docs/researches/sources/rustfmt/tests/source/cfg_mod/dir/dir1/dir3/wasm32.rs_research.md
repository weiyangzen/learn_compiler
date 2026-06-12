# Research: sources/rustfmt/tests/source/cfg_mod/dir/dir1/dir3/wasm32.rs

## Purpose

This file participates in the cfg_attr path-resolution fixture for rustfmt module traversal.

## Important APIs and Data Structures

Visible Rust surfaces include functions: `wasm32`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture. Parent `mod` declarations and path attributes decide whether this child source participates in recursive formatting.

## Dependencies

The fixture depends on the rustfmt parser and pretty-printer. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for basic Rust item formatting.

## Risks

Key risks are normalizing intentionally awkward whitespace so the fixture no longer tests the intended edge case.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure.
