# Research: sources/rust/compiler/rustc_codegen_llvm/src/back/lto.rs

## Purpose

`back/lto.rs` implements LLVM fat LTO and ThinLTO orchestration for the Rust LLVM backend. It gathers local and upstream bitcode, preserves required exported symbols, builds fat merged modules or ThinLTO global indexes, manages ThinLTO incremental reuse keys, runs LTO pass managers, and performs per-module ThinLTO optimization plus final codegen.

## Important APIs and Data Structures

- `run_fat` prepares inputs and returns one merged `ModuleCodegen<ModuleLlvm>` for fat LTO.
- `run_thin` prepares inputs and returns ThinLTO optimization jobs plus reusable work products.
- `prepare_lto` collects exported symbols and reads bitcode from linked rlibs.
- `get_bitcode_slice_from_object_data` extracts raw bitcode or the embedded bitcode section from an object file.
- `run_pass_manager` runs the LTO optimization pipeline and coordinates autodiff post-optimization.
- `optimize_and_codegen_thin_module` performs per-module ThinLTO rename, weak resolution, internalization, import, optimization, and codegen.
- `Buffer`, `ThinData`, and `ModuleBuffer` own LLVM-allocated buffers or ThinLTO state with `Drop` cleanup and `Send`/`Sync` declarations.
- `ThinLTOKeysMap` serializes module cache keys to `thin-lto-past-keys.bin` for incremental reuse.
- `parse_module` parses bitcode for LTO in an LLVM context.

## Control Flow

`prepare_lto` starts by extending the exported-symbol list with profiler, MSan, ASan, PGO, and personality symbols that must survive internalization. It then scans each linked rlib, reads metadata to identify Rust object members, extracts embedded bitcode from each member, and stores it as serialized upstream modules.

For fat LTO, `fat_lto` separates already-parsed modules from serialized bitcode, chooses the costliest regular in-memory module as the base when possible, installs diagnostic handlers, serializes the remaining in-memory modules, sorts serialized modules for determinism, links them through LLVM's linker API, saves temporary bitcode snapshots, and runs a restriction/internalization pass using the preserved-symbol list.

For ThinLTO, `thin_lto` builds `llvm::ThinLTOModule` descriptors for red and green local modules plus upstream modules, creates shared LLVM ThinLTO data, computes or loads incremental cache keys, and splits modules into copy jobs or optimization jobs. `optimize_and_codegen_thin_module` reparses a module, restores embedded bitcode when needed, applies ThinLTO preparation passes in order, invokes `run_pass_manager`, and delegates final artifact emission to `write::codegen`.

## Dependencies

This file depends on `rustc_codegen_ssa` LTO and write abstractions, rlib metadata handling, memory-mapped rlib access, the `object` crate for archive/object parsing, LLVM LTO FFI, self-profiling, diagnostics from `back/write.rs`, and module ownership types from `ModuleLlvm`. It also touches autodiff support through LLVM's Enzyme wrapper and `config::AutoDiff`.

## Integration Points

`back/write.rs` provides target machines, diagnostics, bitcode embedding names, optimization, and codegen used here. The generic codegen backend scheduler passes `FatLtoInput` and `ThinLtoInput` into `run_fat` or `run_thin`, then schedules returned ThinLTO modules for `optimize_and_codegen_thin_module`. The embedded bitcode section name must match `write.rs::embed_bitcode`, and ThinLTO reuse integrates with incremental compilation work products.

## Risks

Bitcode extraction must handle raw bitcode, Mach-O section naming quirks, and missing/corrupt rlib members correctly. Fat LTO serializes modules across contexts, so ownership and diagnostic handler lifetimes are important. ThinLTO stores raw pointers into buffers and C strings; the `Arc<ThinShared>` must keep them alive for all jobs. Cache-key parsing uses a simple space-separated format and assumes module names are UTF-8. Preserved-symbol omissions can lead to LTO removing required runtime symbols, while excessive preservation reduces optimization.

## Test and Build Signals

Signals include successful fat LTO and ThinLTO builds, rlib LTO across upstream crates, incremental ThinLTO reuse and invalidation, saved temporary bitcode stages when `-C save-temps` is enabled, profile/sanitizer/LTO combinations, and LTO diagnostics routed through rustc. Cross-platform tests should cover Darwin embedded bitcode section names, AIX `.ipa`, ELF/COFF objects, raw bitcode inputs, and linker-plugin LTO avoidance.
