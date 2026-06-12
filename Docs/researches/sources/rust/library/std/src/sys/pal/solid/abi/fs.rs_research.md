# Research: sources/rust/library/std/src/sys/pal/solid/abi/fs.rs

## Purpose
This file declares SOLID filesystem ABI constants, types, and external functions for the standard library's SOLID platform layer.

## Important APIs and Data Structures
It re-exports libc-style file constants and types, defines `SOLID_MAX_PATH`, `O_ACCMODE`, directory entry type constants, `S_DIR`, and a C-compatible `dirent` structure. External functions include open, close, read, write, seek, sync, stat, directory iteration, unlink, rename, chmod, utime, and mkdir operations.

## Control Flow
There is no Rust control flow beyond declarations. Callers invoke the `SOLID_FS_*` functions through unsafe FFI and interpret their integer return codes elsewhere.

## Dependencies
The file depends on `libc` and `crate::os::raw::{c_char, c_int, c_uchar}`.

## Integration Points
It is re-exported through `solid/abi/mod.rs` and consumed by SOLID filesystem adapters in the standard library.

## Risks
The main risk is ABI mismatch with SOLID headers, especially `dirent` layout, path length, file mode values, and pointer mutability. All external calls are unsafe and require caller-side buffer and lifetime correctness.

## Test and Build Signals
There are no direct tests. Build-time validation comes from type-checking consumers and target linking against SOLID filesystem symbols.
