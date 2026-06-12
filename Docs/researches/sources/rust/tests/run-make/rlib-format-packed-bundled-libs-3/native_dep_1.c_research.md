# Research: sources/rust/tests/run-make/rlib-format-packed-bundled-libs-3/native_dep_1.c

## Purpose
This native C fixture contributes native symbols or objects to the `rlib-format-packed-bundled-libs-3` test, usually so Rust linking, archive, or FFI behavior can be observed. The source is 1 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- C functions exported/defined here: `native_f1`.

## Control Flow
- The C compiler emits object code for `native_f1`; Rust or linker steps then resolve these symbols from archives/libraries.
- Function bodies are simple and return deterministic values so failures point to linking/FFI rather than computation.

## Dependencies
- No explicit dependencies are declared in the file; its role is as a standalone fixture compiled or read by the local harness.

## Integration Points
- This file integrates with the `rlib-format-packed-bundled-libs-3` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.

## Risks
- Native fixture behavior depends on C compiler, archive, and platform linker conventions.
- The file is very small, so its filename and placement may be as important as its contents.

## Test/Build Signals
- Successful C compilation into an object/static library and later symbol resolution are the relevant signals.
