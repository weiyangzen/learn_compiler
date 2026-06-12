# Research: sources/rustfmt/tests/source/cfg_match/lib.rs

## Purpose

This crate-like fixture exercises the unstable `std::cfg_match!` syntax and formatting of branch bodies that contain module declarations.

## Important APIs and Data Structures

Visible Rust surfaces include modules: `format_me_please_1`, `format_me_please_2`, `format_me_please_3`, `format_me_please_4`; macros: `std::cfg_match!`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture.

## Dependencies

The fixture depends on Rust module syntax, conditional compilation attributes, macro token-tree parsing. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for macros, modules, cfg gates.

## Risks

Key risks are formatting opaque macro tokens as normal Rust; changing cfg-gated item association.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure.
