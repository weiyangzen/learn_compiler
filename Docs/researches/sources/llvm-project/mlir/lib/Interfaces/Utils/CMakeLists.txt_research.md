# Research: sources/llvm-project/mlir/lib/Interfaces/Utils/CMakeLists.txt

## Purpose
This CMake file defines utility libraries under `mlir/lib/Interfaces/Utils`, currently for integer range inference helpers and memory slot utilities.

## Important APIs/data structures
It declares `LLVM_OPTIONAL_SOURCES` for `InferIntRangeCommon.cpp` and `MemorySlotUtils.cpp`. It creates `MLIRInferIntRangeCommon` and `MLIRMemorySlotUtils` with interface utility header directories.

## Control Flow
CMake lists optional sources, then adds each utility library with additional headers, dependencies, and public link libraries.

## Dependencies
`MLIRInferIntRangeCommon` depends on `MLIRInferIntRangeInterfaceIncGen` and links `MLIRShapedOpInterfaces`, `MLIRInferIntRangeInterface`, and `MLIRIR`. `MLIRMemorySlotUtils` links `MLIRIR`.

## Integration Points
The file makes shared non-interface utility implementations available to dialects and analyses without folding them into the core interface targets.

## Risks
Missing links here surface as downstream unresolved symbols. The range common library's dependency on shaped op interfaces is required because it handles shaped dimension inference.

## Test/build signals
Primary signals are successful CMake generation and library builds. Downstream range-analysis and memory-slot tests verify the utility libraries link and behave correctly.
