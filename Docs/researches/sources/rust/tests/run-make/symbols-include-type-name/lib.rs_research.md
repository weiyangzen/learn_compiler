# Research: sources/rust/tests/run-make/symbols-include-type-name/lib.rs

## Purpose
This Rust crate fixture participates in the `symbols-include-type-name` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 14 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `new`, `user`.
- Named types/constants/statics include `Def`.
- Compiler/test-facing attributes include `no_mangle`.

## Control Flow
- Control enters through the declared Rust item(s) `new`, `user`, either from the harness, rustdoc, the linker, doctests, or another listed fixture.

## Dependencies
- Compiler behavior is influenced by attributes such as `no_mangle`.

## Integration Points
- This file integrates with the `symbols-include-type-name` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.

## Test/Build Signals
- Successful compilation, rustdoc rendering, metadata emission, or symbol inspection by the harness is the relevant signal.
