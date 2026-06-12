# Research: sources/rust/tests/run-make/sanitizer-staticlib-link/program.c

## Purpose
This native C fixture contributes native symbols or objects to the `sanitizer-staticlib-link` test, usually so Rust linking, archive, or FFI behavior can be observed. The source is 6 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- C functions exported/defined here: `overflow`, `main`.

## Control Flow
- The C compiler emits object code for `overflow`, `main`; Rust or linker steps then resolve these symbols from archives/libraries.
- Function bodies are simple and return deterministic values so failures point to linking/FFI rather than computation.

## Dependencies
- No explicit dependencies are declared in the file; its role is as a standalone fixture compiled or read by the local harness.

## Integration Points
- This file integrates with the `sanitizer-staticlib-link` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- It participates in linker selection or link-artifact validation.
- It is tied to sanitizer link/runtime coverage.

## Risks
- Native fixture behavior depends on C compiler, archive, and platform linker conventions.

## Test/Build Signals
- Successful C compilation into an object/static library and later symbol resolution are the relevant signals.
