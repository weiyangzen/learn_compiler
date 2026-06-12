# Research: sources/rust/tests/run-make/test-benches/smokebench.rs

## Purpose
This Rust source fixture participates in the `test-benches` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 14 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `smoke_yesiter`, `smoke_noiter`.
- Imports or extern crates visible in the file: `test`.
- Compiler/test-facing attributes include `bench`.

## Control Flow
- Control enters through the declared Rust item(s) `smoke_yesiter`, `smoke_noiter`, either from the harness, rustdoc, the linker, doctests, or another listed fixture.

## Dependencies
- Rust imports/extern crates: `test`.
- Compiler behavior is influenced by attributes such as `bench`.

## Integration Points
- This file integrates with the `test-benches` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.
- Unsafe/extern declarations rely on exact ABI and symbol spelling; mismatches surface as link or runtime failures.
- Feature-gated code is intentionally unstable and may need harness updates as compiler gates evolve.

## Test/Build Signals
- Successful compilation, rustdoc rendering, metadata emission, or symbol inspection by the harness is the relevant signal.
