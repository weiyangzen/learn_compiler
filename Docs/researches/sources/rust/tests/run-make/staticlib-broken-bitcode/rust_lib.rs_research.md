# Research: sources/rust/tests/run-make/staticlib-broken-bitcode/rust_lib.rs

## Purpose
This Rust crate fixture participates in the `staticlib-broken-bitcode` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 6 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `simple_fn`.
- Compiler/test-facing attributes include `link(name = "thin_archive", kind = "static")`.

## Control Flow
- Control enters through the declared Rust item(s) `simple_fn`, either from the harness, rustdoc, the linker, doctests, or another listed fixture.
- Extern blocks cross the Rust/native boundary and make link-time symbol resolution part of the flow.

## Dependencies
- Compiler behavior is influenced by attributes such as `link(name = "thin_archive", kind = "static")`.

## Integration Points
- This file integrates with the `staticlib-broken-bitcode` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.
- Unsafe/extern declarations rely on exact ABI and symbol spelling; mismatches surface as link or runtime failures.

## Test/Build Signals
- Successful compilation, rustdoc rendering, metadata emission, or symbol inspection by the harness is the relevant signal.
