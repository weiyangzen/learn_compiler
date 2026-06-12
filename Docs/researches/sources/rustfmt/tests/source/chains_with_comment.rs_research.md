# Research: sources/rustfmt/tests/source/chains_with_comment.rs

## Purpose

This rustfmt fixture concentrates on comment preservation and rewriting across comments, closures, method chains, raw identifiers or strings.

## Important APIs and Data Structures

Visible Rust surfaces include functions: `main`, `dirty_rev_dep_graph`, `foo`; macros: `crate_version!`, `trace!`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture.

## Dependencies

The fixture depends on comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, closures, method chains, raw identifiers or strings.

## Risks

Key risks are dropping, moving, or over-wrapping comments.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure.
