# Research: sources/rust/tests/run-make/static-extern-type/define-foo.c

## Purpose
This native C fixture contributes native symbols or objects to the `static-extern-type` test, usually so Rust linking, archive, or FFI behavior can be observed. The source is 11 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- C headers included: `stdint.h`.

## Control Flow
- The C compiler emits object code for the file; Rust or linker steps then resolve these symbols from archives/libraries.
- Function bodies are simple and return deterministic values so failures point to linking/FFI rather than computation.

## Dependencies
- C header dependencies: `stdint.h`.

## Integration Points
- This file integrates with the `static-extern-type` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.

## Risks
- Native fixture behavior depends on C compiler, archive, and platform linker conventions.

## Test/Build Signals
- Successful C compilation into an object/static library and later symbol resolution are the relevant signals.
