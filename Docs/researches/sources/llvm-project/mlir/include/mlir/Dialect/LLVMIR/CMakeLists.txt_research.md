# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/CMakeLists.txt

## Purpose

This CMake file orchestrates all TableGen include generation for the LLVMIR dialect family. It covers core LLVM ops/types/attributes/interfaces, LLVM IR conversion helpers, bytecode, Basic PTX interfaces, NVVM traits and ops, and sibling GPU/target dialects ROCDL, VCIX, and XeVM.

## Important APIs and Data Structures

- Generates `LLVMOps`, dialect, enum, and attribute fragments from `LLVMOps.td`.
- Generates `LLVMTypes.*.inc` from `LLVMTypes.td`.
- Generates intrinsic op declarations and conversion tables from `LLVMIntrinsicOps.td`.
- Generates op, attr, and type interfaces from `LLVMInterfaces.td`.
- Generates LLVM IR import/export conversion include files.
- Generates `LLVMDialectBytecode.cpp.inc` from `LLVMDialectBytecode.td`.
- Generates Basic PTX and NVVM SM requirement interface fragments.
- Registers `NVVMOps`, `ROCDLOps`, `VCIXOps`, and `XeVMOps` dialects and docs.

## Control Flow

CMake repeatedly sets `LLVM_TARGET_DEFINITIONS` to the relevant `.td` file, invokes `mlir_tablegen` with a specific generator, then registers a public or dialect TableGen target. Standard `add_mlir_dialect` macros generate op/dialect declarations and definitions for target-specific dialects.

## Dependencies

The file depends on MLIR's CMake TableGen macros and the TableGen source files named in each block. Conversion generation depends on LLVM op and intrinsic definitions carrying metadata for LLVM IR import/export.

## Integration Points

Every public LLVMIR include such as `LLVMDialect.h`, `LLVMAttrs.h`, `LLVMInterfaces.h`, and target dialect headers relies on fragments generated here. Build targets for passes and conversions depend on the named TableGen targets to ensure generated headers exist before compilation.

## Risks

Changing a target name or generator flag can break many downstream includes. The same source files are used for multiple generation modes, so edits to ODS metadata can affect C++ APIs, docs, bytecode, and LLVM IR conversions at once. Dialect names in `add_mlir_dialect` must match generated namespaces and textual dialect names.

## Test and Build Signals

Build signals include successful generation of all `.inc` fragments and documentation targets. Downstream signals include compiling LLVM, NVVM, ROCDL, VCIX, and XeVM dialect users, plus LLVM IR import/export tests that consume generated conversion tables.
