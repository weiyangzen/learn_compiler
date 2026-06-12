# Research: sources/rust/tests/run-make/rlib-format-packed-bundled-libs-3/rust_dep.rs

## Purpose
This Rust source fixture participates in the `rlib-format-packed-bundled-libs-3` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 14 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `rust_dep`.
- Compiler/test-facing attributes include `link(name = "native_dep_1", kind = "static", modifiers = "+whole-archive,+bundle")`, `link(name = "native_dep_2", kind = "static", modifiers = "+whole-archive,-bundle")`, `link(name = "native_dep_3", kind = "static", modifiers = "+bundle")`, `link(name = "native_dep_4", kind = "static", modifiers = "-bundle")`, `no_mangle`.

## Control Flow
- Control enters through the declared Rust item(s) `rust_dep`, either from the harness, rustdoc, the linker, doctests, or another listed fixture.
- Extern blocks cross the Rust/native boundary and make link-time symbol resolution part of the flow.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/rlib-format-packed-bundled-libs-3/native_dep_1.c`, `sources/rust/tests/run-make/rlib-format-packed-bundled-libs-3/native_dep_2.c`, `sources/rust/tests/run-make/rlib-format-packed-bundled-libs-3/native_dep_3.c`, `sources/rust/tests/run-make/rlib-format-packed-bundled-libs-3/native_dep_4.c`.
- Compiler behavior is influenced by attributes such as `link(name = "native_dep_1", kind = "static", modifiers = "+whole-archive,+bundle")`, `link(name = "native_dep_2", kind = "static", modifiers = "+whole-archive,-bundle")`, `link(name = "native_dep_3", kind = "static", modifiers = "+bundle")`, `link(name = "native_dep_4", kind = "static", modifiers = "-bundle")`, `no_mangle`.

## Integration Points
- This file integrates with the `rlib-format-packed-bundled-libs-3` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- Within the listed set it directly references `native_dep_1.c`, `native_dep_2.c`, `native_dep_3.c`, `native_dep_4.c`.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.
- Unsafe/extern declarations rely on exact ABI and symbol spelling; mismatches surface as link or runtime failures.

## Test/Build Signals
- Successful compilation, rustdoc rendering, metadata emission, or symbol inspection by the harness is the relevant signal.
