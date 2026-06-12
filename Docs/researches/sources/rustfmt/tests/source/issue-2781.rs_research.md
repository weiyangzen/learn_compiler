# Research: sources/rustfmt/tests/source/issue-2781.rs

## Purpose

This file is a rustfmt regression fixture for issue 2781, preserving a previously fragile syntax pattern involving comments, modules, method chains, regression coverage.

## Important APIs and Data Structures

Visible Rust surfaces include structs: `Foo`; modules: `inner`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture.

## Dependencies

The fixture depends on Rust module syntax, comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, modules, method chains, regression coverage.

## Risks

Key risks are regressing the historical issue captured by the filename; dropping, moving, or over-wrapping comments.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure.
