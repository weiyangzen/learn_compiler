# Research: sources/rust/src/tools/run-make-support/src/external_deps/llvm.rs

## Purpose
This module provides typed command builders for LLVM tools used by run-make tests.

## Important APIs/Data Structures
Factory functions include `llvm_readobj`, `llvm_profdata`, `llvm_filecheck`, `llvm_objdump`, `llvm_ar`, `llvm_nm`, `llvm_bcanalyzer`, `llvm_dwarfdump`, `llvm_as`, `llvm_dis`, and `llvm_objcopy`. Builder structs embed `Command` and use `impl_common_helpers!`. `llvm_bin_dir()` reads `LLVM_BIN_DIR`.

## Control Flow
Each factory constructs the configured executable path, returns a builder, and typed methods append common flags such as `--elf-output-style`, `merge`, `-o`, `--input-file`, `-d`, `rcus`, `--thin`, `x`, `t`, or `--dump-section`. Callers then execute through macro-provided `run` helpers.

## Dependencies
It depends on `Command`, `env_var`, std path APIs, and the common-helper macro. Runtime dependencies are LLVM binaries and `LLVM_FILECHECK`.

## Integration Points
`c_build.rs` uses `llvm_ar`; tests use readobj/objdump/nm/filecheck/profdata wrappers for object and profile assertions. `lib.rs` re-exports these builders.

## Risks
Executable names are formed without platform suffix handling in this file, so environment paths must match test platform expectations. The typed API covers common options only; generic `arg` remains necessary for less common LLVM flags.

## Test/Build Signals
Successful LLVM command execution and expected output assertions in downstream tests are the main signals. Missing env vars panic early.
