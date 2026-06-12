# Research: sources/rust/compiler/rustc_codegen_ssa/src/back/lto.rs

## Purpose
`lto.rs` provides shared data structures and validation helpers for link-time optimization. It packages local, rlib, and file-backed bitcode for ThinLTO, computes symbols that must survive LTO internalization, and rejects unsupported crate-type/linking combinations.

## Important APIs/Data Structures
- `ThinModule<B>` identifies a single ThinLTO module by index into shared state and exposes `name()`, `cost()`, and `data()`.
- `ThinShared<B>` holds backend-specific ThinLTO shared data, serialized modules, and C-compatible module names.
- `SerializedModule<M>` represents bitcode as a backend-local module buffer, a byte vector extracted from an rlib, or an mmap of an uncompressed file.
- `SerializedModule::from_file()` opens and mmaps a bitcode path; `data()` returns the byte slice for every storage variant.
- `exported_symbols_for_lto()` returns symbol names that must be preserved during LTO.
- `check_lto_allowed()` emits fatal diagnostics for crate and dynamic-linking combinations that cannot use the selected LTO mode.

## Control Flow
ThinLTO setup stores all candidate modules inside `ThinShared`, then hands individual `ThinModule` handles to work scheduling code. A module's `cost()` is derived from bitcode byte length and is used by the backend scheduler as a rough work estimate.

`exported_symbols_for_lto()` first chooses a threshold: crate-local ThinLTO preserves Rust-level symbols, while full fat/thin crate-graph LTO uses the crate types' combined export threshold. It copies eligible non-generic and generic exported symbols from the local crate and, for crate-graph LTO, from each upstream linked rlib. When preserving Rust-level symbols and allocator shims were generated, it adds allocator shim symbols.

`check_lto_allowed()` permits `Lto::ThinLocal` unconditionally, then rejects rlib-only LTO, dylib/proc-macro LTO without `-Zdylib-lto`, and `prefer_dynamic` without dylib LTO.

## Dependencies
- Backend traits `WriteBackendMethods` and `ModuleBufferMethods` for module buffers and ThinLTO shared state.
- Exported symbol queries from `rustc_middle`.
- Crate type and LTO configuration from `rustc_session`.
- Memory mapping through `rustc_data_structures::memmap::Mmap`.
- Allocator and symbol naming helpers from `base` and `symbol_export.rs`.
- Diagnostics from `crate::errors`.

## Integration Points
- `write.rs` uses these types in `ThinLtoInput`, `FatLtoInput`, ThinLTO scheduling, and final LTO execution.
- `symbol_export.rs` supplies symbol names and allocator shim export names used for preservation.
- `CodegenContext` provides the LTO mode, crate types, dynamic-linking preferences, and dylib-LTO flag checked here.
- Rlib bitcode ingestion and incremental pre-LTO bitcode paths feed into `SerializedModule` variants.

## Risks
- `from_file()` panics on open or mmap failures, so callers must only pass valid bitcode files.
- `cost()` is based on bitcode size, which is cheap and stable but only approximate; scheduling may be suboptimal for modules whose optimization cost is not size-proportional.
- Incorrect export thresholds can cause LTO to internalize symbols that the final linker or downstream crates still need.
- Dynamic linking plus LTO is constrained; missing `dylib_lto` validation would produce unsound or unsupported links.

## Test/Build Signals
- LTO test suites should cover `-Clto=thin`, `-Clto=fat`, `-Clto=thin-local`, rlib-only builds, dylib/proc-macro restrictions, and `-Cprefer-dynamic` errors.
- Symbol preservation can be checked by successful links of LTO-built dylibs/cdylibs and by inspecting exported symbol tables.
- Incremental LTO builds exercise the file-backed and rlib-backed serialized module paths.
