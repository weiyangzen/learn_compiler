# Research: sources/rust/tests/run-make/wasm-symbols-different-module/baz.rs

## Purpose
This Rust crate fixture participates in the `wasm-symbols-different-module` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 22 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `allocate`, `deallocate`.
- Module declarations include `foo`.
- Compiler/test-facing attributes include `link(wasm_import_module = "sqlite")`, `no_mangle`.

## Control Flow
- Control enters through the declared Rust item(s) `allocate`, `deallocate`, either from the harness, rustdoc, the linker, doctests, or another listed fixture.
- Extern blocks cross the Rust/native boundary and make link-time symbol resolution part of the flow.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/wasm-symbols-different-module/foo.rs`.
- Compiler behavior is influenced by attributes such as `link(wasm_import_module = "sqlite")`, `no_mangle`.

## Integration Points
- This file integrates with the `wasm-symbols-different-module` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- Within the listed set it directly references `foo.rs`.
- It is part of a WebAssembly-oriented run-make scenario where object sections, imports, or exports are inspected.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.
- Unsafe/extern declarations rely on exact ABI and symbol spelling; mismatches surface as link or runtime failures.

## Test/Build Signals
- Successful compilation, rustdoc rendering, metadata emission, or symbol inspection by the harness is the relevant signal.
