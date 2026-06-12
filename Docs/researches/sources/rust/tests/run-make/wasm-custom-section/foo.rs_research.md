# Research: sources/rust/tests/run-make/wasm-custom-section/foo.rs

## Purpose
This Rust crate fixture participates in the `wasm-custom-section` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 8 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Named types/constants/statics include `A`, `B`.
- Compiler/test-facing attributes include `link_section = "foo"`, `link_section = "bar"`.

## Control Flow
- There is no substantial runtime flow; compilation, item discovery, or documentation output is the behavior under test.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/wasm-custom-section/bar.rs`.
- Compiler behavior is influenced by attributes such as `link_section = "foo"`, `link_section = "bar"`.

## Integration Points
- This file integrates with the `wasm-custom-section` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- Within the listed set it directly references `bar.rs`.
- It is part of a WebAssembly-oriented run-make scenario where object sections, imports, or exports are inspected.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.

## Test/Build Signals
- Successful compilation, rustdoc rendering, metadata emission, or symbol inspection by the harness is the relevant signal.
