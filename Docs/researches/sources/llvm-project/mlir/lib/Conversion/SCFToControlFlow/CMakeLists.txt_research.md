# Research: sources/llvm-project/mlir/lib/Conversion/SCFToControlFlow/CMakeLists.txt

## Purpose
Defines the `MLIRSCFToControlFlow` conversion library target that lowers SCF constructs to ControlFlow and supporting dialect operations.

## Important APIs/data structures
The target builds `SCFToControlFlow.cpp`, depends on generated conversion pass headers, and links public MLIR libraries for Arith, ControlFlow, LLVM dialect attributes, SCF dialect/transforms, and generic transforms.

## Control Flow
CMake registers the conversion library and ensures all dialects used by the lowering patterns are available to linkers and downstream conversion tools.

## Dependencies
Public dependencies are `MLIRArithDialect`, `MLIRControlFlowDialect`, `MLIRLLVMDialect`, `MLIRSCFDialect`, `MLIRSCFTransforms`, and `MLIRTransforms`.

## Integration Points
Backs `populateSCFToControlFlowConversionPatterns` and the generated `SCFToControlFlowPass`. Pipelines that remove structured control flow need this library.

## Risks
The LLVM dialect dependency is needed for loop metadata propagation even though the target lowers primarily to `cf` and `arith`. Removing it would silently break attributes or compilation.

## Test/build signals
Build success should be paired with lowering tests for `scf.for`, `scf.if`, `scf.while`, `scf.parallel`, `scf.execute_region`, `scf.index_switch`, and `scf.forall`.
