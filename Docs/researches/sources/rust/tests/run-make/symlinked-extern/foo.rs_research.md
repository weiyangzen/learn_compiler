# Research: sources/rust/tests/run-make/symlinked-extern/foo.rs

## Purpose
This Rust crate fixture participates in the `symlinked-extern` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 7 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `foo`.
- Named types/constants/statics include `S`.

## Control Flow
- Control enters through the declared Rust item(s) `foo`, either from the harness, rustdoc, the linker, doctests, or another listed fixture.

## Dependencies
- No explicit dependencies are declared in the file; its role is as a standalone fixture compiled or read by the local harness.

## Integration Points
- This file integrates with the `symlinked-extern` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- It participates in linker selection or link-artifact validation.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.

## Test/Build Signals
- Successful compilation, rustdoc rendering, metadata emission, or symbol inspection by the harness is the relevant signal.
