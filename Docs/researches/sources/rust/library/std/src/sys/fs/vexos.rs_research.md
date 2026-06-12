# Research: sources/rust/library/std/src/sys/fs/vexos.rs

## Purpose
This file implements the VEXos filesystem backend using VEX SDK file functions backed by a FatFs-derived implementation. It supplies file operations where possible and reuses unsupported stubs for many directory and link operations.

## Important APIs and Data Structures
- `FileDesc(*mut vex_sdk::FIL)` stores an opaque pointer to a VEXos file object and is marked `Send` and `Sync` with target-specific assumptions.
- `File` owns a `FileDesc` and closes it in `Drop`.
- `FileAttr` is an enum: `Dir` or `File { size }`.
- `DirEntry` stores a `PathBuf`, while `ReadDir` is uninhabited because directory iteration is unsupported.
- `OpenOptions` stores read/write/append/truncate/create/create_new booleans.
- `FilePermissions` is an empty type; `FileType` stores whether an entry is a directory.
- `map_fresult` converts FatFs result codes into Rust `io::ErrorKind` values.

## Control Flow
`File::open` converts the path to C string form, manually enforces `create_new` and `create` existence semantics with `vexFileStatus`, rejects read/write combined access, and selects the appropriate VEX SDK open function. Non-truncating write opens in append mode and seeks back to the start. Reads and writes call `vexFileRead` and `vexFileWrite`. Seeking handles negative end/current offsets manually because VEXos seek accepts only nonnegative offsets. `stat` uses `vexFileStatus` to distinguish directories, then opens files to get size.

## Dependencies
The backend depends on `vex_sdk`, `run_path_with_cstr`, path and ffi types, `SystemTime`, default vectored I/O helpers, and `unsupported.rs` for many missing functions. It does not use `FileDesc` from the Unix fd module because VEXos uses pointer-based file handles.

## Integration Points
`fs/mod.rs` selects this backend for `target_os = "vexos"`. The module provides enough file support for public `std::fs::File` operations but routes unsupported directory/link/removal primitives through the unsupported backend exports.

## Risks
Pointer lifetime safety is central: `FileDesc` must not outlive the `FIL` object and must be closed exactly once. The `Sync` assumption relies on an environment without threads. File positions and lengths are effectively limited by 32-bit VEX SDK offsets. Directory iteration is unsupported because VEXos does not expose directory length. `FilePermissions::set_readonly` panics because permissions do not exist.

## Test and Build Signals
Build success requires VEX SDK functions and `FRESULT` variants. Runtime signals include correct open option validation, create/create_new existence behavior, size retrieval, seek behavior for negative offsets, and complete `map_fresult` error mapping. Tests should also assert unsupported features return `Unsupported` instead of silent no-ops, except the documented permission setter panic.
