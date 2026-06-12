# Research: sources/rustfmt/tests/source/dyn_trait.rs

## Purpose

This is a rustfmt source fixture for comments.

## Important APIs and Data Structures

Visible Rust surfaces include functions: `main`, `method`, `f1`, `f2`; traits: `MyTrait`, `Very_______________________Long__________________Name_______________________________Trait`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture.

## Dependencies

The fixture depends on comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments.

## Risks

Key risks are dropping, moving, or over-wrapping comments.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure.
