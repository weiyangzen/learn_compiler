# Research: sources/rust/tests/run-make/type-mismatch-same-crate-name/crateB.rs

## Purpose
This Rust source fixture participates in the `type-mismatch-same-crate-name` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 4 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `try_foo`, `try_bar`.
- Imports or extern crates visible in the file: `crateA`.

## Control Flow
- Control enters through the declared Rust item(s) `try_foo`, `try_bar`, either from the harness, rustdoc, the linker, doctests, or another listed fixture.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/type-mismatch-same-crate-name/crateA.rs`.
- Rust imports/extern crates: `crateA`.

## Integration Points
- This file integrates with the `type-mismatch-same-crate-name` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- Within the listed set it directly references `crateA.rs`.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.
- Unsafe/extern declarations rely on exact ABI and symbol spelling; mismatches surface as link or runtime failures.
- The file is very small, so its filename and placement may be as important as its contents.

## Test/Build Signals
- Successful compilation, rustdoc rendering, metadata emission, or symbol inspection by the harness is the relevant signal.
