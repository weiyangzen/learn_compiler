# Research: sources/rust/compiler/rustc_codegen_gcc/tools/generate_intrinsics.py

## Purpose

`generate_intrinsics.py` regenerates architecture-specific LLVM-to-GCC intrinsic mappings for rustc_codegen_gcc from LLVM TableGen JSON output.

## Important APIs/Data Structures

Important APIs are `run_command`, `clone_repository`, `append_intrinsic`, `convert_to_string`, `extract_intrinsics_from_llvm`, and `update_intrinsics`. The key data structure is a dictionary mapping LLVM target prefixes to lists of `(llvm_intrinsic_name, clang_builtin_name)` pairs, which is rendered into `src/intrinsic/archs.rs`.

## Control Flow

The script locates or clones a sparse LLVM repository checkout, runs `llvm-tblgen llvm/IR/Intrinsics.td --dump-json`, filters records with `TargetPrefix` and `ClangBuiltinName`, normalizes names from TableGen's `int_*` form to `llvm.*`, sorts by architecture/name, and writes Rust match functions for generated mappings.

## Dependencies

Dependencies include Python `json`, `os`, `re`, `sys`, `subprocess`, `git`, `llvm-tblgen`, a sparse checkout of `llvm-project`, and the expected output path next to the tool.

## Integration Points

The generated `archs.rs` integrates with the backend's LLVM intrinsic translation layer, while `check_intrinsics_duplicates.py` validates that generated mappings do not duplicate manual mappings.

## Risks

Risks include LLVM TableGen schema changes, missing or invalid Clang builtin names, fragile string rendering into Rust code, and interactive repository update prompts that are awkward for automation.

## Test/Build Signals

Signals are successful `llvm-tblgen` execution, regenerated Rust code compiling in rustc_codegen_gcc, and duplicate checks passing after generation.
