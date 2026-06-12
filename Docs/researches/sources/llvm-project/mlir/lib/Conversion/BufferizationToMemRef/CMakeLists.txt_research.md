# Research: sources/llvm-project/mlir/lib/Conversion/BufferizationToMemRef/CMakeLists.txt

## Purpose
Defines the `MLIRBufferizationToMemRef` conversion library for lowering Bufferization dialect operations into MemRef-oriented IR.

## Important APIs/data structures
Uses `add_mlir_conversion_library` with `BufferizationToMemRef.cpp` as the implementation source and header exposure under `mlir/Conversion/BufferizationToMemRef`.

## Control Flow
The build rule declares the generated pass dependency, then links all dialect and transform libraries required by the implementation.

## Dependencies
Links Bufferization dialect/transforms, SCF, Func, Arith, MemRef, Pass, and Transforms libraries.

## Integration Points
The target is pulled into the parent conversion tree and supplies the pass implementation used by MLIR conversion pipelines that clean up Bufferization IR.

## Risks
The target must link both dialect IR libraries and transform helpers; omitting `MLIRBufferizationTransforms` would break dealloc lowering helper symbols.

## Test/build signals
Build success confirms the conversion library dependency graph. Pass tests should instantiate the generated pass and verify Bufferization ops disappear in favor of MemRef/SCF/Func operations.
