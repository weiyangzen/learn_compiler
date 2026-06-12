# Research: sources/rust/compiler/rustc_codegen_gcc/target_specs/m68k-unknown-linux-gnu.json

## Purpose

`m68k-unknown-linux-gnu.json` defines a custom Rust target specification for testing rustc_codegen_gcc on big-endian 32-bit m68k Linux GNU systems.

## Important APIs/Data Structures

The important data fields are `arch`, `cpu`, `llvm-target`, `data-layout`, `target-endian`, `target-pointer-width`, `max-atomic-width`, dynamic linking options, split-debuginfo support, `target-family`, and `_mcount` profiling symbol selection.

## Control Flow

Rustc reads the JSON target spec when invoked with `--target`. The target data controls layout, pointer width, atomics, linking, TLS support, and codegen assumptions before the GCC backend emits target-specific code.

## Dependencies

Dependencies are rustc's JSON target parser, the m68k cross GCC/linker used by tests, and the VM/qemu execution path configured by the test harness. The `llvm-target` field remains part of rustc target metadata even when GCC is the codegen backend.

## Integration Points

The file integrates with `CG_GCC_TEST_TARGET=m68k-unknown-linux-gnu` paths in the lang-test harness and with cross-linking through `${target}-gcc`.

## Risks

Risks include data-layout drift from the actual GCC target ABI, unsupported atomics above 32 bits, big-endian assumptions missed by tests, and runtime harness failures if the chroot or qemu setup does not match the spec.

## Test/Build Signals

Signals are successful `rustc --target ... --print target-spec-json` style validation, cross compilation with the GCC backend, and m68k run tests passing under the configured VM.
