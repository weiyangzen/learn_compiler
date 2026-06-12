# Research: sources/rust/tests/run-make/rustdoc-error-lines/input.rs

## Purpose
This Rust source fixture participates in the `rustdoc-error-lines` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 26 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `foo`, `bar`.

## Control Flow
- Control enters through the declared Rust item(s) `foo`, `bar`, either from the harness, rustdoc, the linker, doctests, or another listed fixture.

## Dependencies
- No explicit dependencies are declared in the file; its role is as a standalone fixture compiled or read by the local harness.

## Integration Points
- This file integrates with the `rustdoc-error-lines` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- It participates in rustdoc output, doctest, JSON, scrape-examples, or dep-info validation.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.
- Feature-gated code is intentionally unstable and may need harness updates as compiler gates evolve.

## Test/Build Signals
- Successful compilation, rustdoc rendering, metadata emission, or symbol inspection by the harness is the relevant signal.
