# Research: sources/rustfmt/tests/source/issue-1211.rs

## Purpose

This file is a rustfmt regression fixture for issue 1211, preserving a previously fragile syntax pattern involving method chains, match arms, raw identifiers or strings, regression coverage.

## Important APIs and Data Structures

Visible Rust surfaces include functions: `main`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture.

## Dependencies

The fixture depends on the rustfmt parser and pretty-printer. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for method chains, match arms, raw identifiers or strings, regression coverage.

## Risks

Key risks are regressing the historical issue captured by the filename.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure.
