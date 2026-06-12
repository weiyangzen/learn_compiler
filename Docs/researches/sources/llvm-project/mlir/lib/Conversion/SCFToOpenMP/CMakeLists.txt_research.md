# Research: sources/llvm-project/mlir/lib/Conversion/SCFToOpenMP/CMakeLists.txt

## Purpose
Defines the `MLIRSCFToOpenMP` conversion library target that lowers SCF constructs to OpenMP dialect operations.

## Important APIs/data structures
The target builds `SCFToOpenMP.cpp`, declares additional header directories, depends on generated conversion pass headers, links LLVM `Core`, and publicly links analysis, arith, LLVM dialect, OpenMP dialect, SCF dialect, and transforms.

## Control Flow
CMake registers the conversion implementation as a library target available to OpenMP lowering pipelines.

## Dependencies
Depends on `MLIRConversionPassIncGen`, `MLIRAnalysis`, `MLIRArithDialect`, `MLIRLLVMDialect`, `MLIROpenMPDialect`, `MLIRSCFDialect`, and `MLIRTransforms`.

## Integration Points
The library should provide the implementation for SCF-to-OpenMP pass and pattern APIs in `SCFToOpenMP.cpp`. It complements SCF lowering alternatives such as ControlFlow, EmitC, and GPU.

## Risks
The additional header directory points at `mlir/Conversion/SCFToStandard`, which may be legacy naming and should be kept in mind if include layout changes. OpenMP conversion often depends on analysis and LLVM attributes, so dependency pruning is risky.

## Test/build signals
Build success confirms the target wiring. Functional tests should lower SCF loops/parallel constructs to OpenMP dialect and verify interaction with arith, LLVM metadata, and analysis-dependent legality.
