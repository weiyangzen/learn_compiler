# Research: sources/rust/tests/run-make/staticlib-dylib-linkage/foo.c

## Purpose
This native C fixture contributes native symbols or objects to the `staticlib-dylib-linkage` test, usually so Rust linking, archive, or FFI behavior can be observed. The source is 10 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- C functions exported/defined here: `foo`, `main`.
- C headers included: `assert.h`.

## Control Flow
- The C compiler emits object code for `foo`, `main`; Rust or linker steps then resolve these symbols from archives/libraries.
- Function bodies are simple and return deterministic values so failures point to linking/FFI rather than computation.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/staticlib-dylib-linkage/bar.rs`, `sources/rust/tests/run-make/staticlib-dylib-linkage/foo.rs`.
- C header dependencies: `assert.h`.

## Integration Points
- This file integrates with the `staticlib-dylib-linkage` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- Within the listed set it directly references `bar.rs`, `foo.rs`.
- It participates in linker selection or link-artifact validation.

## Risks
- Native fixture behavior depends on C compiler, archive, and platform linker conventions.
- Extern symbol spelling must match Rust declarations or link assertions will fail.

## Test/Build Signals
- Successful C compilation into an object/static library and later symbol resolution are the relevant signals.
