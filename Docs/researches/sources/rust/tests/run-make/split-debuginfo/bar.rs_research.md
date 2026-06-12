# Research: sources/rust/tests/run-make/split-debuginfo/bar.rs

## Purpose
This Rust crate fixture participates in the `split-debuginfo` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 13 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `print`, `make_bar`.
- Named types/constants/statics include `Bar`.
- Macro invocations visible in the file include `println!`.

## Control Flow
- Control enters through the declared Rust item(s) `print`, `make_bar`, either from the harness, rustdoc, the linker, doctests, or another listed fixture.
- Macro expansion is part of the effective flow through `println!`.

## Dependencies
- No explicit dependencies are declared in the file; its role is as a standalone fixture compiled or read by the local harness.

## Integration Points
- This file integrates with the `split-debuginfo` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.

## Test/Build Signals
- Successful compilation, rustdoc rendering, metadata emission, or symbol inspection by the harness is the relevant signal.
