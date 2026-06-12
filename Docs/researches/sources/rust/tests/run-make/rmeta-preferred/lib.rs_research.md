# Research: sources/rust/tests/run-make/rmeta-preferred/lib.rs

## Purpose
This Rust crate fixture participates in the `rmeta-preferred` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 14 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `foo`.
- Imports or extern crates visible in the file: `rmeta_aux`, `rmeta_aux::Foo`.

## Control Flow
- Control enters through the declared Rust item(s) `foo`, either from the harness, rustdoc, the linker, doctests, or another listed fixture.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/rmeta-preferred/rmeta_aux.rs`.
- Rust imports/extern crates: `rmeta_aux`, `rmeta_aux::Foo`.
- Tool dependency signaled in source text: `rustc`.
- Tool dependency signaled in source text: `cc`.

## Integration Points
- This file integrates with the `rmeta-preferred` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- Within the listed set it directly references `rmeta_aux.rs`.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.
- Unsafe/extern declarations rely on exact ABI and symbol spelling; mismatches surface as link or runtime failures.

## Test/Build Signals
- Successful compilation, rustdoc rendering, metadata emission, or symbol inspection by the harness is the relevant signal.
