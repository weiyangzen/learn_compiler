# Research: sources/llvm-project/mlir/unittests/Dialect/CMakeLists.txt

## Purpose
This top-level dialect unittest CMake file declares the base dialect tests and includes per-dialect subdirectories.

## Important APIs/Data Structures
It defines `MLIRDialectTests` with `BroadcastShapeTest.cpp`, links `MLIRIR` and `MLIRDialect`, and calls `add_subdirectory` for AMDGPU, ArmSME, Index, Linalg, LLVMIR, MemRef, OpenACC, SCF, SparseTensor, SPIRV, SMT, Transform, and Utils.

## Control Flow
CMake first creates the shared `MLIRDialectTests` target, then descends into each dialect-specific directory.

## Dependencies
This file depends on MLIR CMake unittest helpers and the core `MLIRIR`/`MLIRDialect` libraries.

## Integration Points
It is the aggregation point that makes dialect unittest directories visible from the MLIR build tree.

## Risks
Removing an `add_subdirectory` silently drops an entire dialect's tests. The base target only covers generic trait utility tests.

## Test/Build Signals
Successful configuration should create `MLIRDialectTests` and recurse into all listed dialect unittest directories.
