# Research: sources/rust/tests/run-make/rustdoc-merge-directory-alias/dep1.rs

## Purpose
This Rust source fixture participates in the `rustdoc-merge-directory-alias` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 10 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Named types/constants/statics include `Dep1`, `Dep2`, `Dep3`, `Dep4`, `Dep5`.
- Compiler/test-facing attributes include `doc(alias = "dep1_missing")`.

## Control Flow
- There is no substantial runtime flow; compilation, item discovery, or documentation output is the behavior under test.

## Dependencies
- Compiler behavior is influenced by attributes such as `doc(alias = "dep1_missing")`.

## Integration Points
- This file integrates with the `rustdoc-merge-directory-alias` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- It participates in rustdoc output, doctest, JSON, scrape-examples, or dep-info validation.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.

## Test/Build Signals
- Successful compilation, rustdoc rendering, metadata emission, or symbol inspection by the harness is the relevant signal.
