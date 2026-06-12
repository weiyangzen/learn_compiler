# Research: sources/rust/tests/run-make/symbol-visibility/a_rust_dylib.rs

## Purpose
This Rust source fixture participates in the `symbol-visibility` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 17 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `public_rust_function_from_rust_dylib`, `public_c_function_from_rust_dylib`, `public_generic_function_from_rust_dylib`.
- Imports or extern crates visible in the file: `an_rlib`.
- Compiler/test-facing attributes include `no_mangle`.

## Control Flow
- Control enters through the declared Rust item(s) `public_rust_function_from_rust_dylib`, `public_c_function_from_rust_dylib`, `public_generic_function_from_rust_dylib`, either from the harness, rustdoc, the linker, doctests, or another listed fixture.
- Extern blocks cross the Rust/native boundary and make link-time symbol resolution part of the flow.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/symbol-visibility/an_rlib.rs`.
- Rust imports/extern crates: `an_rlib`.
- Compiler behavior is influenced by attributes such as `no_mangle`.

## Integration Points
- This file integrates with the `symbol-visibility` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- Within the listed set it directly references `an_rlib.rs`.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.
- Unsafe/extern declarations rely on exact ABI and symbol spelling; mismatches surface as link or runtime failures.

## Test/Build Signals
- Successful compilation, rustdoc rendering, metadata emission, or symbol inspection by the harness is the relevant signal.
