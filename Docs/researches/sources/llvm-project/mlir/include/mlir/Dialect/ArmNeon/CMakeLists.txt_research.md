# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmNeon/CMakeLists.txt

## Purpose
This CMake file defines generation for the ArmNeon dialect, its documentation, LLVM intrinsic conversion table, and transform operation subdirectory.

## Important APIs/Data Structures
It calls `add_mlir_dialect(ArmNeon arm_neon)`, generates dialect documentation, sets `LLVM_TARGET_DEFINITIONS` to `ArmNeon.td`, generates `ArmNeonConversions.inc` with `-gen-llvmir-conversions`, creates `MLIRArmNeonConversionsIncGen`, and adds the `TransformOps` subdirectory.

## Control Flow
CMake first wires the dialect op generation through `add_mlir_dialect`, then generates LLVM IR conversion metadata from the same TableGen file. The transform operation build rules are configured afterward in a nested directory.

## Dependencies
It depends on MLIR CMake macros for dialect generation, docs, TableGen, and subdirectory inclusion. The source dependency is `ArmNeon.td`.

## Integration Points
The generated conversion table is consumed by LLVM lowering code for intrinsic-backed ArmNeon operations. The transform op subdirectory exposes transform dialect pattern descriptors for ArmNeon-specific lowering.

## Risks
If conversion generation is omitted, the dialect may still parse but fail to lower to LLVM intrinsics. Incorrect dialect naming affects docs, op assembly names, and generated target names.

## Test/Build Signals
Signals are successful `MLIRArmNeonConversionsIncGen` generation, dialect doc generation, and inclusion of transform op generated files. End-to-end lowering tests should validate that ArmNeon ops convert to LLVM.
