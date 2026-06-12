# Research: sources/rustc_codegen_gcc/src/back/lto.rs

## Purpose

`back/lto.rs` implements the GCC backend's fat LTO path. Because libgccjit cannot merge contexts in memory like LLVM, this code materializes objects, feeds them back to GCC with LTO options, and combines them into a monolithic module for final codegen.

## Important APIs/Data Structures

- `run_fat()` is the public fat-LTO entry point used by the backend write pipeline.
- `prepare_lto()` extracts Rust object members from upstream rlibs into a temporary directory.
- `fat_lto()` partitions in-memory and serialized modules, chooses a base module, adds LTO object paths as GCC driver options, and invokes `write::codegen()`.
- `LtoData` carries upstream serialized modules and the `TempDir`.
- `ModuleBuffer` wraps a path and implements `ModuleBufferMethods`, though `data()` currently returns an empty slice.

## Control Flow

`run_fat()` creates a diagnostic context from the shared emitter, prepares upstream rlib modules, and delegates to `fat_lto()`. `fat_lto()` separates already in-memory modules from serialized bitcode inputs, chooses a regular in-memory module as the base when possible, compiles the other in-memory modules to temporary LTO object files, sorts all serialized inputs for determinism, then adds each local module path to the base GCC context. Temporary bitcode save hooks are called before and after the placeholder internalization phase. The temporary directory is stored in `GccContext` so files survive until final linking, and final object production is delegated to `codegen()`.

## Dependencies

The implementation depends on `rustc_codegen_ssa` LTO and write types, `object` archive parsing, `rmeta_link` for locating object members inside rlibs, `Mmap`, `tempfile`, libgccjit `OutputKind`, `gcc_util::new_context()`, `back::write::{codegen, save_temp_bitcode}`, and backend types such as `GccContext`, `SyncContext`, and `LtoMode`.

## Integration Points

`back/write.rs` consumes `LtoMode::Fat` to perform the two-stage LTO object generation. The rlib extraction path integrates with rustc metadata so only Rust object members are used. `save_temp_bitcode()` integrates with rustc's `-Csave-temps` path but is still unimplemented.

## Risks

Several LLVM-like LTO concepts are placeholders: module cost is always zero, symbol internalization is commented out, `ModuleBuffer::data()` is empty, and non-local serialized module variants are unimplemented. Temporary object-file naming relies on archive member names. GCC toolchain consistency is required across compilation and linking. `save_temp_bitcode()` will panic if `save_temps` is enabled.

## Test/Build Signals

Signals include fat-LTO builds across multiple CGUs and upstream rlibs, deterministic output ordering, successful final links with `-flto=auto`, behavior when all inputs are serialized, and negative tests for `-Csave-temps` until `save_temp_bitcode()` is implemented.
