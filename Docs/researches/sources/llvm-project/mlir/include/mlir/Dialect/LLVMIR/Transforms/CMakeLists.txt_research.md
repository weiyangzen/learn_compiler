# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/Transforms/CMakeLists.txt

## Purpose
Configures TableGen generation for LLVM dialect transform pass declarations, C API wrappers, and pass documentation.

## Important APIs/data structures
- Sets `LLVM_TARGET_DEFINITIONS` to `Passes.td`.
- Generates `Passes.h.inc` with `-gen-pass-decls -name LLVM`.
- Generates C API header and implementation includes with prefix `LLVM`.
- Defines `MLIRLLVMPassIncGen` as the dialect TableGen target.
- Generates pass documentation as `LLVMPasses`.

## Control flow
CMake first selects the TableGen source, emits C++ and C API include fragments, creates an aggregate TableGen target, and then emits documentation from the same pass definitions.

## Dependencies
Depends on MLIR CMake macros `mlir_tablegen`, `add_mlir_dialect_tablegen_target`, and `add_mlir_doc`, plus `Passes.td`.

## Integration points
The generated `Passes.h.inc` is included by the transform headers in this directory. C API generated fragments integrate LLVM dialect passes with MLIR's C registration surface.

## Risks
Changing the TableGen target name or prefix can break generated include users. Documentation and C API output rely on the same `Passes.td`; incomplete pass definitions will propagate to all generated artifacts.

## Test/build signals
The primary signal is a successful CMake/TableGen build of `MLIRLLVMPassIncGen`. Documentation generation also validates that `Passes.td` can be parsed for pass docs.
