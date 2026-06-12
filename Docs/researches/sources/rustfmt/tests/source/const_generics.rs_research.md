# Research: sources/rustfmt/tests/source/const_generics.rs

## Purpose

This is a rustfmt source fixture for comments, const/generic syntax.

## Important APIs and Data Structures

Visible Rust surfaces include functions: `main`, `foo`, `const_generics_on_params`; structs: `Message`, `RectangularArray`, `Foo`; traits: `Foo`; constants: `X`, `Y`, `ASD`, `BBBB`, `DDDD`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture.

## Dependencies

The fixture depends on comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, const/generic syntax.

## Risks

Key risks are dropping, moving, or over-wrapping comments.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure.
