# Research: sources/rust/compiler/rustc_codegen_llvm/src/coverageinfo/llvm_cov.rs

## Purpose

`coverageinfo/llvm_cov.rs` provides safe-ish Rust wrappers around coverage-specific LLVM wrapper functions. It hides raw byte-buffer construction, converts LLVM-provided names into `CString`, serializes filename tables and function mappings, computes LLVM-compatible hashes, and exposes the current LLVM coverage mapping version.

This file is the boundary between Rust coverage map generation and LLVM's coverage serialization routines.

## Important APIs and Data Structures

- `covmap_var_name`, `covmap_section_name`, and `covfun_section_name` ask LLVM for platform-specific global and section names.
- `create_pgo_func_name_var` creates the PGO function-name global used by instrumentation.
- `write_filenames_to_buffer` serializes the CGU filename table.
- `Regions` groups code, expansion, and branch region vectors and provides `has_no_regions`.
- `write_function_mappings_to_buffer` serializes a single function's local file mapping, expressions, and regions.
- `hash_bytes` delegates to LLVM's indexed profile hash implementation.
- `mapping_version` returns LLVM's current coverage mapping version.

## Control Flow

Name functions call `llvm::build_byte_buffer` with the relevant LLVM writer, then wrap the resulting bytes in `CString`, asserting that names contain no NUL.

`write_filenames_to_buffer` transforms a slice of strings into parallel pointer and length arrays, then passes them to `LLVMRustCoverageWriteFilenamesToBuffer`. `write_function_mappings_to_buffer` destructures `Regions` to force all region kinds to be considered, then passes each vector as a pointer/length pair to LLVM. The safety contract is that pointers and lengths are from the same allocation and LLVM does not retain them after the call.

## Dependencies

This file depends on local `coverageinfo::ffi` layouts and the `crate::llvm` wrapper layer. The real serialization format is owned by LLVM, so these wrappers must stay in sync with the wrapper function signatures and the FFI structs.

## Integration Points

`coverageinfo/mapgen.rs` uses filename serialization, hashing, section names, and mapping version. `coverageinfo/mapgen/covfun.rs` uses function mapping serialization, function-name hashing, and covfun section naming. Other coverage instrumentation paths can use `create_pgo_func_name_var` when emitting profile name globals.

## Risks

The pointer/length FFI boundary is the main risk. Empty vectors must still be acceptable to LLVM with their pointer values. `CString` creation assumes LLVM never emits NUL bytes in names. Hashing and mapping version must match LLVM exactly or `llvm-cov` may fail to associate covfun records with covmap filename tables. If LLVM adds new region types, `Regions` and the destructuring in `write_function_mappings_to_buffer` must be updated.

## Test/Build Signals

Signals include coverage-enabled compiler tests, `llvm-cov` successfully reading produced binaries, platform tests for section-name differences, and version assertion success in `mapgen::finalize`. Buffer serialization regressions generally show up as malformed coverage maps, missing files, or mismatched function records.
