# Research: sources/rust/compiler/rustc_codegen_gcc/src/back/lto.rs

## Purpose

`back/lto.rs` implements fat LTO support for the GCC backend. Because libgccjit contexts cannot be merged in memory like LLVM modules, it collects upstream object data and combines GCC-produced objects through GCC/LTO driver options.

## Important APIs and Data Structures

- `run_fat()` is the public fat-LTO entry point.
- `LtoData` stores upstream serialized modules and a temporary directory.
- `prepare_lto()` extracts relevant object members from linked rlibs into temp files.
- `fat_lto()` selects a base in-memory module, serializes other modules, attaches object paths as driver options, and calls final `codegen()`.
- `ModuleBuffer` wraps a module path and implements `ModuleBufferMethods`.

## Control Flow

`run_fat()` creates a diagnostic context, prepares upstream LTO inputs, and calls `fat_lto()`. Preparation memory-maps each rlib, reads rmeta object-file links, parses archive members, writes matching object data to a temp directory, and records them as local serialized modules. `fat_lto()` separates in-memory from serialized inputs, chooses a regular in-memory base module, compiles additional in-memory modules to LTO object files, sorts serialized modules for determinism, adds their paths to the base GCC context in fat LTO mode, preserves the temp directory on the module, and delegates to `back::write::codegen`.

## Dependencies

The file depends on `gccjit`, `object` archive parsing, rustc LTO/write traits, rmeta linking, memory maps, tempdirs, diagnostics, profiling, and backend `GccContext`, `GccCodegenBackend`, `LtoMode`, and optimization-level conversion.

## Integration Points

The rustc codegen backend invokes this when fat LTO is requested. It shares final object emission with `back/write.rs` and uses `save_temp_bitcode()` placeholders for save-temps integration.

## Risks

Several paths are unimplemented, including all-serialized incremental input and non-local serialized module variants. `ModuleBuffer::data()` returns an empty slice because GCC LTO is path-based here, which may surprise generic callers. Toolchain consistency is critical for GCC LTO. Temporary directory lifetime is intentionally extended until after linking.

## Test and Build Signals

Signals include successful `-Clto` builds, deterministic module ordering, no missing object paths from rlibs, successful final object generation through `write.rs`, and no GCC LTO frontend/linker warnings that become test failures.
