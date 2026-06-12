# Research: sources/rust/tests/run-make/wasm-symbols-not-exported/bar.rs

## Purpose
This Rust crate fixture participates in the `wasm-symbols-not-exported` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 34 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `alloc`, `dealloc`, `foo`, `a`, `b`.
- Named types/constants/statics include `B`, `A`.
- Imports or extern crates visible in the file: `core::alloc::*`.
- Compiler/test-facing attributes include `global_allocator`, `no_mangle`, `alloc_error_handler`, `panic_handler`.
- Macro invocations visible in the file include `assert_eq!`.

## Control Flow
- Control enters through the declared Rust item(s) `alloc`, `dealloc`, `foo`, `a`, `b`, either from the harness, rustdoc, the linker, doctests, or another listed fixture.
- Extern blocks cross the Rust/native boundary and make link-time symbol resolution part of the flow.
- Macro expansion is part of the effective flow through `assert_eq!`.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/wasm-symbols-not-exported/foo.rs`.
- Rust imports/extern crates: `core::alloc::*`.
- Compiler behavior is influenced by attributes such as `global_allocator`, `no_mangle`, `alloc_error_handler`, `panic_handler`.

## Integration Points
- This file integrates with the `wasm-symbols-not-exported` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- Within the listed set it directly references `foo.rs`.
- It is part of a WebAssembly-oriented run-make scenario where object sections, imports, or exports are inspected.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.
- Unsafe/extern declarations rely on exact ABI and symbol spelling; mismatches surface as link or runtime failures.
- Feature-gated code is intentionally unstable and may need harness updates as compiler gates evolve.

## Test/Build Signals
- Successful compilation, rustdoc rendering, metadata emission, or symbol inspection by the harness is the relevant signal.
